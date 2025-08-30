# TypeScript Style Guide (for Bun CLI Projects)

We use strict TypeScript with Bun's native TypeScript support for CLI applications that require strong type safety and larger codebases.

## Module Structure

- Use ES6 modules (`import`/`export`) exclusively
- Place imports at the top, organized by: built-ins, external packages, internal modules
- Use named exports for utilities, default exports for main components/classes
- Keep modules focused on a single responsibility

```typescript
// Node.js built-ins (Bun compatible)
import { readFile } from 'node:fs/promises';
import { parseArgs } from 'node:util';

// External packages
import chalk from 'chalk';
import { Command } from 'commander';

// Internal imports
import { CLIError } from './errors.js';
import { Logger } from './logger.js';
import type { BuildOptions, CLIResult } from './types.js';

export class BuildCommand extends Command {
  // Implementation
}
```

## CLI Type Definitions

- Use `interface` for command options and configuration objects
- Use `type` for unions, result types, and computed types
- Define clear error types and result types
- Use generic constraints for reusable command patterns

```typescript
interface BaseCommandOptions {
  verbose?: boolean;
  quiet?: boolean;
  config?: string;
  help?: boolean;
}

interface BuildOptions extends BaseCommandOptions {
  output: string;
  watch?: boolean;
  sourcemap?: boolean;
  minify?: boolean;
}

type CommandResult<T = unknown> = {
  success: true;
  data: T;
  exitCode: 0;
} | {
  success: false;
  error: string;
  exitCode: number;
};

type LogLevel = 'error' | 'warn' | 'info' | 'debug';

// Generic command interface
interface CLICommand<TOptions extends BaseCommandOptions = BaseCommandOptions> {
  name: string;
  description: string;
  execute(options: TOptions): Promise<CommandResult>;
}
```

## Command Class Design

- Use classes for complex command implementations
- Use simple functions for straightforward commands
- Implement proper error handling with typed errors
- Support both programmatic and CLI usage

```typescript
export class BuildCommand implements CLICommand<BuildOptions> {
  readonly name = 'build';
  readonly description = 'Build the project';

  private readonly logger: Logger;

  constructor(logger: Logger = new Logger()) {
    this.logger = logger;
  }

  async execute(options: BuildOptions): Promise<CommandResult<BuildResult>> {
    try {
      this.validateOptions(options);
      
      const buildResult = await this.performBuild(options);
      
      this.logger.info(chalk.green('Build completed successfully'));
      return {
        success: true,
        data: buildResult,
        exitCode: 0
      };
    } catch (error) {
      if (error instanceof CLIError) {
        this.logger.error(chalk.red(error.message));
        return {
          success: false,
          error: error.message,
          exitCode: error.exitCode
        };
      }
      
      throw error; // Re-throw unexpected errors
    }
  }

  private validateOptions(options: BuildOptions): void {
    if (!options.output) {
      throw new CLIError('Output directory is required', 1);
    }
  }

  private async performBuild(options: BuildOptions): Promise<BuildResult> {
    // Build implementation
    return {
      outputPath: options.output,
      duration: 1500,
      filesGenerated: 3
    };
  }
}
```

## Error Handling

- Create custom error classes with proper typing
- Use discriminated unions for result types
- Provide clear error messages with context
- Include exit codes for different error scenarios

```typescript
export class CLIError extends Error {
  readonly name = 'CLIError';
  
  constructor(
    message: string,
    readonly exitCode: number = 1,
    readonly suggestions?: string[]
  ) {
    super(message);
  }

  toJSON() {
    return {
      name: this.name,
      message: this.message,
      exitCode: this.exitCode,
      suggestions: this.suggestions
    };
  }
}

export class ValidationError extends CLIError {
  constructor(field: string, value: unknown, constraint: string) {
    super(
      `Invalid ${field}: ${value} does not meet ${constraint}`,
      2,
      [`Please check the ${field} value and try again`]
    );
  }
}

// Result type with discriminated union
type ParseResult<T> = 
  | { success: true; data: T; warnings?: string[] }
  | { success: false; errors: ValidationError[] };

export const parseConfigFile = async <T>(path: string): Promise<ParseResult<T>> => {
  try {
    const content = await readFile(path, 'utf-8');
    const data = JSON.parse(content) as T;
    
    return { success: true, data };
  } catch (error) {
    return {
      success: false,
      errors: [new ValidationError('config', path, 'valid JSON format')]
    };
  }
};
```

## Argument Parsing & Validation

- Use strong typing for command arguments
- Implement validation with clear error messages
- Support both object and CLI argument interfaces

```typescript
import { parseArgs } from 'node:util';

type ParsedArgs<T> = {
  values: T;
  positionals: string[];
};

interface ArgDefinition {
  type: 'string' | 'boolean';
  short?: string;
  default?: string | boolean;
  required?: boolean;
}

type ArgSchema<T> = {
  [K in keyof T]: ArgDefinition;
};

export const parseArguments = <T extends Record<string, string | boolean>>(
  argv: string[],
  schema: ArgSchema<T>
): ParsedArgs<T> => {
  const options = Object.entries(schema).reduce((acc, [key, def]) => {
    acc[key] = {
      type: def.type,
      short: def.short,
      default: def.default
    };
    return acc;
  }, {} as Record<string, any>);

  const { values, positionals } = parseArgs({
    args: argv,
    options,
    allowPositionals: true
  });

  // Validate required fields
  Object.entries(schema).forEach(([key, def]) => {
    if (def.required && !(key in values)) {
      throw new ValidationError(key, undefined, 'required');
    }
  });

  return {
    values: values as T,
    positionals
  };
};

// Usage example
const buildArgsSchema = {
  output: { type: 'string', short: 'o', required: true },
  watch: { type: 'boolean', short: 'w', default: false },
  verbose: { type: 'boolean', short: 'v', default: false }
} as const;

type BuildArgs = {
  output: string;
  watch: boolean;
  verbose: boolean;
};

const parsed = parseArguments<BuildArgs>(process.argv.slice(2), buildArgsSchema);
```

## Bun-Specific CLI Patterns

- Leverage Bun's fast startup and built-in APIs
- Use Bun's native file operations and process management
- Take advantage of Bun's bundling for single-file executables

```typescript
import { spawn } from 'bun';
import { file, write } from 'bun';

export class FileProcessor {
  async processFile(inputPath: string, outputPath: string): Promise<void> {
    // Use Bun's optimized file operations
    const inputFile = file(inputPath);
    const content = await inputFile.text();
    
    const processed = this.transform(content);
    
    await write(outputPath, processed);
  }

  async executeSubprocess(command: string, args: string[]): Promise<CommandResult> {
    try {
      const proc = spawn({
        cmd: [command, ...args],
        stdout: 'pipe',
        stderr: 'pipe'
      });

      const result = await proc.exited;
      
      if (result === 0) {
        return {
          success: true,
          data: await new Response(proc.stdout).text(),
          exitCode: 0
        };
      } else {
        const errorOutput = await new Response(proc.stderr).text();
        return {
          success: false,
          error: errorOutput,
          exitCode: result
        };
      }
    } catch (error) {
      return {
        success: false,
        error: `Failed to execute ${command}: ${error.message}`,
        exitCode: 1
      };
    }
  }

  private transform(content: string): string {
    // Transform logic
    return content.toUpperCase();
  }
}
```

## Testing CLI Applications

- Use Bun's native test runner for fast execution
- Mock external dependencies and file system operations
- Test command execution end-to-end

```typescript
import { expect, test, describe, beforeEach, afterEach } from 'bun:test';
import { spawn } from 'bun';
import { mkdtemp, rm } from 'node:fs/promises';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

describe('BuildCommand', () => {
  let tempDir: string;

  beforeEach(async () => {
    tempDir = await mkdtemp(join(tmpdir(), 'cli-test-'));
  });

  afterEach(async () => {
    await rm(tempDir, { recursive: true });
  });

  test('should build project successfully', async () => {
    const buildCommand = new BuildCommand();
    
    const result = await buildCommand.execute({
      output: join(tempDir, 'dist'),
      watch: false,
      verbose: false
    });

    expect(result.success).toBe(true);
    expect(result.exitCode).toBe(0);
    
    if (result.success) {
      expect(result.data.outputPath).toBe(join(tempDir, 'dist'));
      expect(result.data.filesGenerated).toBeGreaterThan(0);
    }
  });

  test('should handle missing output directory', async () => {
    const buildCommand = new BuildCommand();
    
    const result = await buildCommand.execute({
      output: '',
      watch: false,
      verbose: false
    });

    expect(result.success).toBe(false);
    expect(result.exitCode).toBe(1);
    
    if (!result.success) {
      expect(result.error).toContain('Output directory is required');
    }
  });

  test('CLI integration test', async () => {
    // Test the actual CLI executable
    const proc = spawn({
      cmd: ['bun', 'run', './bin/cli.js', 'build', '--output', tempDir],
      cwd: process.cwd()
    });

    const exitCode = await proc.exited;
    expect(exitCode).toBe(0);
  });
});
```

## Configuration Management

- Support multiple configuration formats
- Implement configuration validation and merging
- Provide clear configuration precedence

```typescript
interface CLIConfig {
  output: string;
  watch: boolean;
  plugins: string[];
  exclude: string[];
}

type ConfigSource = 'default' | 'file' | 'env' | 'cli';

interface ConfigValue<T> {
  value: T;
  source: ConfigSource;
}

export class ConfigManager {
  private config: Map<keyof CLIConfig, ConfigValue<any>> = new Map();

  async loadConfig(configPath?: string): Promise<CLIConfig> {
    // Load defaults
    this.setDefault('output', './dist');
    this.setDefault('watch', false);
    this.setDefault('plugins', []);
    this.setDefault('exclude', []);

    // Load from config file
    if (configPath) {
      await this.loadConfigFile(configPath);
    }

    // Load from environment
    this.loadEnvironmentVars();

    return this.buildFinalConfig();
  }

  setFromCLI<K extends keyof CLIConfig>(key: K, value: CLIConfig[K]): void {
    this.config.set(key, { value, source: 'cli' });
  }

  private setDefault<K extends keyof CLIConfig>(key: K, value: CLIConfig[K]): void {
    if (!this.config.has(key)) {
      this.config.set(key, { value, source: 'default' });
    }
  }

  private async loadConfigFile(path: string): Promise<void> {
    try {
      const configFile = file(path);
      const content = await configFile.json();
      
      Object.entries(content).forEach(([key, value]) => {
        if (this.isValidConfigKey(key)) {
          this.config.set(key, { value, source: 'file' });
        }
      });
    } catch (error) {
      throw new CLIError(`Failed to load config file: ${error.message}`, 1);
    }
  }

  private loadEnvironmentVars(): void {
    const envMapping: Record<string, keyof CLIConfig> = {
      'CLI_OUTPUT': 'output',
      'CLI_WATCH': 'watch'
    };

    Object.entries(envMapping).forEach(([envVar, configKey]) => {
      const value = process.env[envVar];
      if (value !== undefined) {
        this.config.set(configKey, {
          value: this.parseEnvValue(value, configKey),
          source: 'env'
        });
      }
    });
  }

  private parseEnvValue(value: string, key: keyof CLIConfig): any {
    switch (key) {
      case 'watch':
        return value.toLowerCase() === 'true';
      case 'plugins':
      case 'exclude':
        return value.split(',').map(s => s.trim());
      default:
        return value;
    }
  }

  private buildFinalConfig(): CLIConfig {
    return {
      output: this.config.get('output')?.value || './dist',
      watch: this.config.get('watch')?.value || false,
      plugins: this.config.get('plugins')?.value || [],
      exclude: this.config.get('exclude')?.value || []
    };
  }

  private isValidConfigKey(key: string): key is keyof CLIConfig {
    return ['output', 'watch', 'plugins', 'exclude'].includes(key);
  }
}
```