# Peroxide / MediusPHP

## A PHP Mediator for Pure CQRS and Event-driven Applications

MediusPHP is a PHP library designed to facilitate the implementation of **Pure CQRS** (Command Query Responsibility Segregation) patterns and event-driven architectures. It enforces strict separation between commands and queries, making your application naturally ready for **asynchronous processing** and **event sourcing**.

## Why Pure CQRS?

In pure CQRS, commands **do not return values** - they only execute actions. This approach:

- **Async-ready**: Commands can be queued and processed later without blocking
- **Event Sourcing friendly**: Commands produce events, not return values
- **Predictable**: Generate IDs before sending commands (ULID, UUID, Snowflake)
- **Decoupled**: Callers don't depend on handler responses

## Installation

```bash
composer require peroxide/medius
```

Requirements:
- PHP 8.2+
- `psr/container` ^2.0 (PSR-11)

## Interfaces

MediusPHP provides interfaces to ensure your handlers follow the correct pattern:

```php
namespace MediusPHP\Interface;

/**
 * @template TCommand of object
 */
interface CommandHandlerInterface
{
    /**
     * @param TCommand $command
     */
    public function handle(object $command): void;
}
```

```php
namespace MediusPHP\Interface;

/**
 * @template TQuery of object
 * @template TResponse
 */
interface QueryHandlerInterface
{
    /**
     * @param TQuery $query
     * @return TResponse
     */
    public function handle(object $query): mixed;
}
```

```php
namespace MediusPHP\Interface;

/**
 * @template TEvent of object
 */
interface EventHandlerInterface
{
    /**
     * @param TEvent $event
     */
    public function handle(object $event): void;
}
```

## Quick Start

### 1. Define your Commands and Queries

```php
// Commands modify state - include all needed data (including IDs)
readonly class CreateUserCommand
{
    public function __construct(
        public string $id,
        public string $name,
        public string $email
    ) {}
}

readonly class UpdateUserCommand
{
    public function __construct(
        public string $userId,
        public string $name
    ) {}
}

// Queries retrieve data (read-only)
readonly class GetUserByIdQuery
{
    public function __construct(
        public string $userId
    ) {}
}

readonly class ListUsersQuery
{
    public function __construct(
        public ?string $status = null
    ) {}
}
```

### 2. Create Handlers for each Command/Query

```php
use MediusPHP\Mediator;
use MediusPHP\Interface\CommandHandlerInterface;
use MediusPHP\Interface\QueryHandlerInterface;

/**
 * @implements CommandHandlerInterface<CreateUserCommand>
 */
class CreateUserHandler implements CommandHandlerInterface
{
    public function __construct(
        private UserRepository $userRepository,
        private Mediator $mediator
    ) {}

    public function handle(CreateUserCommand $command): void
    {
        $user = new User(
            id: $command->id,
            name: $command->name,
            email: $command->email
        );
        
        $this->userRepository->save($user);
        
        $this->mediator->publish(new UserCreatedEvent(
            userId: $command->id,
            name: $command->name,
            email: $command->email
        ));
    }
}

/**
 * @implements QueryHandlerInterface<GetUserByIdQuery, User|null>
 */
class GetUserByIdHandler implements QueryHandlerInterface
{
    public function __construct(
        private UserRepository $userRepository
    ) {}

    public function handle(GetUserByIdQuery $query): ?User
    {
        return $this->userRepository->find($query->userId);
    }
}
```

### 3. Configure the Mediator

MediusPHP supports **PSR-11 Container** for automatic dependency injection:

```php
use MediusPHP\Mediator;
use Psr\Container\ContainerInterface;

$container = new YourContainer();

// With PSR-11 Container (recommended)
$mediator = new Mediator($container);

// Register handlers by class name - container resolves dependencies
$mediator->registerHandler(CreateUserCommand::class, CreateUserHandler::class);
$mediator->registerHandler(GetUserByIdQuery::class, GetUserByIdHandler::class);

// Or with instance (useful for testing)
$mediator->registerHandler(GetUserByIdQuery::class, new GetUserByIdHandler($userRepository));
```

### 4. Dispatch Commands and Queries

```php
use Symfony\Component\Uid\Ulid;

// Generate ID before sending command (Pure CQRS)
$userId = (string) Ulid::generate();

// Send a command (write operation - returns void)
$mediator->send(new CreateUserCommand(
    id: $userId,
    name: 'John Doe',
    email: 'john@example.com'
));

// ID is already available!
echo "Created user: $userId";

// Dispatch a query (read operation - returns data)
$user = $mediator->send(new GetUserByIdQuery(userId: $userId));

echo $user->name; // "John Doe"
```

## Events

MediusPHP also supports event-driven architecture for broadcasting changes. Events are perfect for Event Sourcing:

```php
use MediusPHP\Interface\EventHandlerInterface;

class UserCreatedEvent
{
    public function __construct(
        public string $userId,
        public string $name,
        public string $email
    ) {}
}

/**
 * @implements EventHandlerInterface<UserCreatedEvent>
 */
class SendWelcomeEmailHandler implements EventHandlerInterface
{
    public function handle(UserCreatedEvent $event): void
    {
        // Send welcome email
        $this->mailer->send($event->email, "Welcome {$event->name}!");
    }
}

/**
 * @implements EventHandlerInterface<UserCreatedEvent>
 */
class AuditLogHandler implements EventHandlerInterface
{
    public function handle(UserCreatedEvent $event): void
    {
        // Log to audit system
        $this->logger->info("User created: {$event->userId}");
    }
}

// Register multiple handlers for same event (single call)
$mediator->subscribe(UserCreatedEvent::class, [
    SendWelcomeEmailHandler::class,
    AuditLogHandler::class,
]);

// Or subscribe multiple events at once
$mediator->subscribe([
    UserCreatedEvent::class => [
        SendWelcomeEmailHandler::class,
        AuditLogHandler::class,
    ],
    OrderCreatedEvent::class => [
        SendOrderConfirmationHandler::class,
        UpdateInventoryHandler::class,
    ],
]);

// Dispatch an event to notify all listeners
$mediator->publish(new UserCreatedEvent(
    userId: $userId,
    name: 'John Doe',
    email: 'john@example.com'
));
```

## Dependency Injection

MediusPHP uses **PSR-11 Container** to resolve handlers automatically. Register your handlers in your container:

```php
// Laravel example
app()->singleton(CreateUserHandler::class, fn() => new CreateUserHandler(
    app(UserRepository::class),
    app(Mediator::class)
));

// Symfony example
$container->set(CreateUserHandler::class, new CreateUserHandler(
    $container->get(UserRepository::class),
    $container->get(Mediator::class)
));

// PHP-DI example
$builder->addDefinitions([
    CreateUserHandler::class => autowire(),
]);
```

Then register by class name:

```php
$mediator->registerHandler(CreateUserCommand::class, CreateUserHandler::class);

// Container will resolve CreateUserHandler with all dependencies
$mediator->send(new CreateUserCommand(...));
```

## Async Events

MediusPHP supports asynchronous event dispatching via multiple backends:

```php
use MediusPHP\MediatorFactory;
use MediusPHP\DISPATCHER_MODE;

// Synchronous (default)
$mediator = MediatorFactory::create($container);

// Synchronous (explicit)
$mediator = MediatorFactory::create($container, DISPATCHER_MODE::SYNC);

// Asynchronous backends
$mediator = MediatorFactory::create($container, DISPATCHER_MODE::ASYNC_REACTPHP);
$mediator = MediatorFactory::create($container, DISPATCHER_MODE::ASYNC_SWOOLE);
$mediator = MediatorFactory::create($container, DISPATCHER_MODE::ASYNC_HYPERF);
$mediator = MediatorFactory::create($container, DISPATCHER_MODE::ASYNC_PCNTL);
```

### Mark Events as Async

```php
// Single event
$mediator->markAsync(UserCreatedEvent::class);

// Multiple events
$mediator->markAsync([
    UserCreatedEvent::class,
    OrderCreatedEvent::class,
]);

// All events async
$mediator->markAllAsync();
```

### Usage

```php
// Sync event (default) - executes immediately
$mediator->publish(new UserLoggedInEvent(...));

// Async event (if marked) - dispatches to backend
$mediator->publish(new UserCreatedEvent(...));
```

### Dispatcher Modes

| Mode | Backend | Environment | Installation |
|------|---------|-------------|--------------|
| `SYNC` | Synchronous | Any | None |
| `ASYNC_REACTPHP` | ReactPHP Event Loop | CLI/Web | `composer require react/event-loop` |
| `ASYNC_SWOOLE` | Swoole Coroutines | CLI (server) | Swoole extension |
| `ASYNC_HYPERF` | Hyperf Coroutines | Hyperf framework | `composer require hyperf/coroutine` |
| `ASYNC_PCNTL` | PCNTL Fork | CLI (Unix) | PCNTL extension |

### Event Serialization

Events are serialized automatically using PHP's native `serialize()`. Use scalar types or implement `__serialize()` / `__unserialize()` for complex data:

```php
readonly class UserCreatedEvent
{
    public function __construct(
        public string $userId,
        public string $name,
        public string $email
    ) {}
}
```

## Benefits

- **Pure CQRS**: Commands return void, queries return data - strict separation
- **PSR-11 Ready**: Automatic dependency injection via container
- **Async-ready**: Queue commands for background processing without refactoring
- **Event Sourcing ready**: Commands produce events naturally
- **Predictable IDs**: Generate IDs before commands (ULID, UUID, Snowflake)
- **Testable**: Easy to unit test handlers in isolation
- **Decoupled**: Handlers are independent of each other
- **Single Responsibility**: Each handler handles one type of request

## Road to Event Sourcing

MediusPHP is designed to evolve into a full Event Sourcing system:

```
Command → Handler → Event Store → Projections → Read Models
```

1. **Commands** capture intent (immutable)
2. **Handlers** validate and produce **Events**
3. **Events** are stored in Event Store
4. **Projections** build read models from events
5. **Queries** read from projections

This architecture enables:
- Complete audit trail
- Time-travel debugging
- Event replay for new projections
- Distributed systems with message queues

