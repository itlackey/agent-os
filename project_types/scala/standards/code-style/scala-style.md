# Scala Style Guide

We use Scala 2.13 with a preference for functional programming patterns while leveraging object-oriented features for modeling and abstraction when appropriate.

## Package Structure

- Organize code in packages that reflect domain boundaries
- Place imports at the top, organized by: standard library, external dependencies, internal packages
- Use package objects for utility functions and constants
- Keep files focused on a single responsibility

```scala
package com.company.service

import scala.util.{Try, Success, Failure, Using}
import scala.collection.mutable
import scala.concurrent.duration._
import akka.actor.typed.ActorRef
import com.typesafe.config.Config

import com.company.model.User
import com.company.util.Validation

class UserService(database: DatabaseService) {
  // Implementation
}

object UserService {
  // Factory methods and utilities
}
```

## Class Design

- Use classes for stateful objects and when inheritance/polymorphism adds value
- Prefer composition over inheritance
- Use private fields for internal state
- Leverage Scala 2.13's improved collections and type inference
- Use companion objects for factory methods and constants

```scala
class UserService(private val database: DatabaseService) {
  private val cache = mutable.Map.empty[String, User]

  def this(config: Config) = 
    this(new DatabaseService(config))

  def findUser(id: String): Option[User] = {
    cache.get(id).orElse {
      val user = database.findUserById(id)
      user.foreach(cache.update(id, _))
      user
    }
  }

  // Using Scala 2.13's improved collection methods
  def findUsers(ids: Set[String]): Map[String, User] = {
    val missingIds = ids -- cache.keySet
    val foundUsers = database.findUsersByIds(missingIds)
    foundUsers.foreach { case (id, user) => cache.update(id, user) }
    cache.view.filterKeys(ids).toMap
  }

  private def invalidateCache(id: String): Unit = {
    cache.remove(id)
  }
}

// Companion object for factory methods
object UserService {
  def apply(config: Config): UserService = 
    new UserService(new DatabaseService(config))
    
  val DefaultCacheSize = 1000
}
```

## Functional Programming

- Prefer immutable data structures and pure functions
- Use Scala 2.13's improved collection methods (map, filter, fold, groupMap, etc.)
- Leverage pattern matching and partial functions
- Use Option, Either, and Try for handling missing values and errors
- Take advantage of Scala 2.13's LazyList and performance improvements

```scala
import scala.collection.immutable.LazyList

// Data transformation pipeline using Scala 2.13 collection improvements
def processUsers(users: List[User]): List[UserSummary] = {
  users
    .view  // Create a lazy view for better performance
    .filter(_.active)
    .map(user => UserSummary(user.id, user.name, user.email))
    .to(List)
    .sortBy(_.name)
}

// Using groupMap (new in Scala 2.13)
def groupUsersByDepartment(users: List[User]): Map[String, List[String]] = {
  users.groupMap(_.department)(_.name)
}

// Using tapEach for side effects (Scala 2.13)
def processUsersWithLogging(users: List[User]): List[UserSummary] = {
  users
    .filter(_.active)
    .tapEach(user => logger.debug(s"Processing user: ${user.id}"))
    .map(user => UserSummary(user.id, user.name, user.email))
}

// Higher-order function for validation with better type inference
def createValidator[T](validationRules: T => List[String]): T => Either[List[String], T] = 
  data => validationRules(data) match {
    case Nil => Right(data)
    case errors => Left(errors)
  }

// Pattern matching with Scala 2.13 improvements
def processResult(result: Try[User]): String = result match {
  case Success(user) => s"Found user: ${user.name}"
  case Failure(exception) => s"Error: ${exception.getMessage}"
}

// Using LazyList for potentially infinite sequences
def generateUserIds(prefix: String): LazyList[String] = {
  LazyList.from(1).map(i => s"$prefix-$i")
}
```

## Concurrency Patterns

- Use Futures for asynchronous operations with better ExecutionContext management
- Handle errors with recover, recoverWith, and transform
- Use for-comprehensions for sequential async operations
- Leverage Scala 2.13's improved Future combinators
- Prefer typed Actors (Akka Typed) for stateful concurrent operations

```scala
import scala.concurrent.{Future, ExecutionContext}
import scala.util.{Success, Failure, Using}
import scala.concurrent.duration._

class DataProcessor(implicit ec: ExecutionContext) {
  
  // Using Future.traverse for better performance than Future.sequence
  def processMultipleFiles(filePaths: List[String]): Future[List[ProcessedFile]] = {
    Future.traverse(filePaths)(processFile).recover {
      case ex => throw new ProcessingException(s"Failed to process files: ${ex.getMessage}")
    }
  }

  // Using transform for both success and failure cases (Scala 2.13)
  def processFileWithRetry(path: String): Future[ProcessedFile] = {
    processFile(path).transform(
      success = identity,
      failure = {
        case _: TransientException => processFile(path) // Retry once
        case ex => ex
      }
    )
  }

  // Using Resource management with Using (Scala 2.13)
  def processFileWithResource(path: String): Try[ProcessedFile] = {
    Using(scala.io.Source.fromFile(path)) { source =>
      val content = source.mkString
      ProcessedFile(path, content.length.toString)
    }
  }

  // Timeout handling with better error messages
  def processWithTimeout(path: String, timeout: FiniteDuration): Future[ProcessedFile] = {
    val timeoutFuture = akka.pattern.after(timeout, system.scheduler) {
      Future.failed(new TimeoutException(s"Processing $path timed out after $timeout"))
    }
    
    Future.firstCompletedOf(List(processFile(path), timeoutFuture))
  }

  private def processFile(path: String): Future[ProcessedFile] = {
    Future.successful(ProcessedFile(path, "processed"))
  }
}
```

## Error Handling

- Create custom exception classes for domain-specific errors
- Use Try for operations that may fail, with Using for resource management
- Use Either for business logic errors
- Leverage Scala 2.13's improved error handling utilities
- Provide descriptive error messages with context

```scala
import scala.util.{Try, Using, Success, Failure}

// Custom exceptions
class ValidationException(message: String, cause: Throwable = null) 
  extends Exception(message, cause)

class BusinessLogicException(message: String) extends Exception(message)

// Error handling with Try and Using (Scala 2.13)
def parseUserFromFile(filePath: String): Try[User] = {
  Using(scala.io.Source.fromFile(filePath)) { source =>
    val data = source.mkString
    parseJson(data).as[User]
  }.flatten.recover {
    case ex: JsonParseException => 
      throw new ValidationException(s"Invalid user data in $filePath: ${ex.getMessage}", ex)
    case ex: java.io.FileNotFoundException =>
      throw new ValidationException(s"User file not found: $filePath", ex)
  }
}

// Business logic with Either and improved collection methods
def validateUser(user: User): Either[List[String], User] = {
  val validations = List(
    Option.when(user.name.trim.isEmpty)("Name cannot be empty"),
    Option.when(!user.email.contains("@"))("Invalid email format"),
    Option.when(user.age < 0)("Age cannot be negative"),
    Option.when(user.age > 150)("Age seems unrealistic")
  ).flatten
  
  Either.cond(validations.isEmpty, user, validations)
}

// Using partitionMap for error collection (Scala 2.13)
def validateUsers(users: List[User]): (List[String], List[User]) = {
  users.partitionMap(validateUser) match {
    case (errors, validUsers) => 
      (errors.flatten, validUsers)
  }
}

// Chain validations with flatMap
def validateAndSaveUser(user: User, service: UserService): Either[String, User] = {
  for {
    validatedUser <- validateUser(user).left.map(_.mkString(", "))
    existingUser <- Option(service.findExistingUser(validatedUser.email))
      .toLeft(validatedUser)
      .left.map(_ => s"User with email ${validatedUser.email} already exists")
    savedUser <- Try(service.saveUser(validatedUser))
      .toEither
      .left.map(ex => s"Failed to save user: ${ex.getMessage}")
  } yield savedUser
}
```

## Scala 2.13 Specific Features

- Leverage literal types for compile-time safety
- Use improved string interpolation and multiline strings
- Take advantage of collection performance improvements
- Utilize new utility methods and better type inference

```scala
// Literal types for compile-time constants
def processStatus(status: "active" | "inactive" | "pending"): String = status match {
  case "active" => "User is active"
  case "inactive" => "User is inactive" 
  case "pending" => "User registration pending"
}

// Improved string interpolation with raw strings
val sqlQuery = raw"""
  SELECT u.id, u.name, u.email
  FROM users u 
  WHERE u.status = '${status}'
    AND u.created_at > '${startDate}'
  ORDER BY u.name
"""

// Using to() method for collection conversion
def convertToVector[T](list: List[T]): Vector[T] = 
  list.to(Vector)

// Better collection factory methods
val userMap: Map[String, User] = Map.from(
  users.view.map(u => u.id -> u)
)

// Improved unfold operations
def fibonacciSequence(limit: Int): LazyList[Int] = {
  LazyList.unfold((0, 1)) { case (a, b) =>
    if (a > limit) None
    else Some((a, (b, a + b)))
  }
}

// Using view for efficient chaining
def processLargeDataset(data: List[Data]): List[ProcessedData] = {
  data.view
    .filter(_.isValid)
    .map(transform)
    .filter(_.isComplete)
    .to(List)
}
```

## Scaladoc Documentation

- Use Scaladoc for comprehensive documentation
- Document all public APIs with parameter types, return types, and examples
- Use @param, @return, @throws, @since tags appropriately
- Include usage examples in @example tags
- Document Scala 2.13 specific features and performance characteristics

```scala
/**
 * Represents a user in the system with Scala 2.13 optimizations
 * 
 * @param id unique user identifier
 * @param name user's display name
 * @param email user's email address
 * @param active whether the user account is active
 * @param metadata additional user metadata (using Map for better performance in 2.13)
 * @since 2.13
 */
case class User(
  id: String, 
  name: String, 
  email: String, 
  active: Boolean,
  metadata: Map[String, String] = Map.empty
)

/**
 * Service for managing user data and operations
 * 
 * Leverages Scala 2.13 collection improvements for better performance
 * and memory efficiency.
 * 
 * @param database the database service for persistence
 * @param cacheSize maximum number of users to cache (default: 1000)
 */
class UserService(
  private val database: DatabaseService,
  cacheSize: Int = 1000
) {
  
  /**
   * Find a user by ID with caching
   * 
   * Uses Scala 2.13's improved Map performance for caching.
   * 
   * @param id the user ID to search for
   * @return Some(user) if found, None otherwise
   * @throws DatabaseException when database connection fails
   * 
   * @example
   * {{{
   * val userService = new UserService(database)
   * userService.findUser("123") match {
   *   case Some(user) => println(user.name)
   *   case None => println("User not found")
   * }
   * }}}
   */
  def findUser(id: String): Option[User] = {
    // Implementation
  }

  /**
   * Process and transform user data efficiently
   * 
   * Uses Scala 2.13's `view` for lazy evaluation and better memory usage
   * with large datasets.
   * 
   * @param users list of user objects to process
   * @return filtered and sorted list of active users
   * @note This method uses lazy evaluation for better performance with large datasets
   */
  def processUsers(users: List[User]): List[UserSummary] = {
    // Implementation using .view for performance
  }

  /**
   * Batch find users by multiple IDs
   * 
   * @param ids set of user IDs to find
   * @return map of found users keyed by ID
   * @throws DatabaseException when database connection fails
   * @since 2.13
   */
  def findUsers(ids: Set[String]): Map[String, User] = {
    // Implementation
  }
}

/**
 * Companion object providing factory methods and constants
 */
object UserService {
  /** Default cache size for user service instances */
  val DefaultCacheSize: Int = 1000
  
  /**
   * Create a UserService with default configuration
   * 
   * @param config application configuration
   * @return configured UserService instance
   */
  def apply(config: Config): UserService = 
    new UserService(new DatabaseService(config))
}
```

