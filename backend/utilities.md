---
description: "Model resolution, validation, sanitization, rate limiting, helpers, and exceptions."
---

# Utilities & Exceptions

These helper classes and exceptions support model resolution, validation, sanitization, rate limiting, and error handling across the package.

## ModelResolver

Use `LakM\Commenter\ModelResolver` to resolve the configured models instead of hard-coding class names. This is important when your application swaps in custom comment, reaction, guest, or user models in `config/commenter.php`.

```php
use LakM\Commenter\ModelResolver;

ModelResolver::commentClass();  // configured 'commenter.model'
ModelResolver::commentModel();  // app(commentClass()) instance
ModelResolver::commentQuery();  // new query on the configured comment model

ModelResolver::replyClass();
ModelResolver::replyModel();
ModelResolver::replyQuery();

ModelResolver::guestClass();    // configured 'commenter.guest_model'
ModelResolver::guestModel();
ModelResolver::guestQuery();

ModelResolver::reactionClass(); // configured 'commenter.reaction_model'
ModelResolver::reactionModel();
ModelResolver::reactionQuery();

ModelResolver::userClass();     // configured 'commenter.user_model'
ModelResolver::userModel();
ModelResolver::userQuery();
```

`commentQuery()` and `replyQuery()` return a `MessageBuilder`; `reactionQuery()` returns a `ReactionBuilder`.

## Helpers

`LakM\Commenter\Helpers` contains static helpers used by views, Livewire components, and your own code.

```php
use LakM\Commenter\Helpers;

Helpers::checkCommentableModelValidity($post); // true, or throws InvalidModelException
Helpers::checkCommenterModelValidity($user);   // true, or throws InvalidModelException

Helpers::isDefaultTheme();
Helpers::isGithubTheme();
Helpers::isModernTheme();

Helpers::getAuthGuard();                       // active StatefulGuard (guest guard in secure guest mode)
Helpers::canPinMsg($post, $comment);           // pin gate + pin config check
Helpers::getReactionEmoji('like');             // configured plain icon or null
Helpers::getReactionEmoji('like', true);       // configured filled icon or null
```

- `checkCommentableModelValidity()` and `checkCommenterModelValidity()` enforce the `CommentableContract` / `CommenterContract` interfaces.
- The theme helpers compare `commenter.theme` with `default`, `github`, and `modern`.
- `getAuthGuard()` returns the `guest` guard when secure guest mode is enabled, otherwise the configured `commenter.auth_guard` or Laravel's default guard.
- `canPinMsg()` checks the `pin-message` gate through `Gate::allows()` and the matching `commenter.pin.enable_comment` / `enable_reply` flag.
- `getReactionEmoji()` reads `commenter.reactions.{type}.icon.plain` or `.filled`.

## ValidationRules

`LakM\Commenter\ValidationRules::get($model, $type)` returns validation rules for a commentable model:

```php
use LakM\Commenter\ValidationRules;

$createRules = ValidationRules::get($post, 'create');
$updateRules = ValidationRules::get($post, 'update');
```

- `'create'` — requires `text`. In guest mode (without secure guest mode), `name` is required and `email` is required when `commenter.guest_mode.email_enabled` is true; both must be unique in the guests table ignoring the current request IP. In auth mode only `text` is required.
- `'update'` — requires `text`.

You can replace the built-in rule sets with static callbacks:

```php
use LakM\Commenter\ValidationRules;

ValidationRules::createCommentUsing(
    fn ($model) => ['text' => ['required', 'string', 'max:2000']]
);

ValidationRules::updateCommentUsing(
    fn ($model) => ['text' => ['required', 'string', 'max:2000']]
);
```

Callbacks receive the commentable model and must return a validation rules array. Like the action `$using` callbacks, these are static state — reset them when they are no longer needed.

## Purifier

`LakM\Commenter\Purifier::clean($value)` sanitizes user-supplied HTML so saved comments only contain a safe subset of markup.

```php
use LakM\Commenter\Purifier;

$text = Purifier::clean('<p>Hello <script>alert(1)</script><strong>world</strong></p>');
// '<p>Hello <strong>world</strong></p>'

$fields = Purifier::clean(['text' => '<b>Hi</b>', 'count' => 3]);
// ['text' => '<p><b>Hi</b></p>', 'count' => 3]
```

- Arrays are cleaned recursively; non-string values are returned unchanged.
- Allowed elements: `div`, `b`, `strong`, `i`, `em`, `u`, `a` (`href`, `title`, `target`), `ul`, `ol`, `li`, `p`, `br`, `span`, and `img` (`src`, `alt`, `width`, `height`, `title`).
- Allowed link schemes: `http`, `https`, `mailto`, `tel`; relative links and media are allowed.
- Inline-only output is wrapped in `<p>...</p>`. Empty input returns an empty string.

## GuestModeRateLimiter

`LakM\Commenter\GuestModeRateLimiter` rate-limits verification-link requests per email address using Laravel's `RateLimiter` with the key `guest-mode-verify-link:{email}`.

```php
use LakM\Commenter\GuestModeRateLimiter;

GuestModeRateLimiter::$maxAttempts = 5;
GuestModeRateLimiter::$decaySeconds = 120;

$allowed = GuestModeRateLimiter::limiter('jane@example.com');
```

`limiter($email)` returns the boolean result of `RateLimiter::attempt()`: `false` once the attempts are exhausted for the decay window. Configure this behavior through the public static properties.

## Exceptions

All exceptions live under `LakM\Commenter\Exceptions` and extend PHP's `\Exception`.

| Exception | Factory | When it is thrown |
| --- | --- | --- |
| `CommentLimitExceededException` | `make(string $modelName, ?int $limit)` | `Commentable::canCreateComment()` when the comment limit is reached. |
| `ReplyLimitExceededException` | `make(?int $limit)` | Reply form validation when the reply limit is reached. |
| `InvalidModelException` | `make(string $message)` | `Helpers` contract checks when a model does not implement the required contract. |
| `InvalidEditorIDException` | `make()` | Livewire editor setup when the editor ID is not a valid UUID. |

```php
use LakM\Commenter\Exceptions\CommentLimitExceededException;
use LakM\Commenter\Exceptions\InvalidModelException;

try {
    InvalidModelException::make('Custom validation message');
} catch (\\Throwable $e) {
    // ...
}
```

## API Reference

### `LakM\Commenter\Exceptions\CommentLimitExceededException`

Thrown when a commentable model's comment limit is exceeded.

- **Kind:** final class
- **Source:** `src/Exceptions/CommentLimitExceededException.php`
- **Extends:** `Exception`
- **Implements:** `Stringable`, `Throwable`

#### `LakM\Commenter\Exceptions\CommentLimitExceededException::make()`

```php
public static function make(string $modelName, ?int $limit): static
```

Create an exception for the given model name and limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$modelName` | `string` | — | — |
| `$limit` | `?int` | — | — |

**Returns:** `static`

### `LakM\Commenter\Exceptions\InvalidEditorIDException`

Thrown when an invalid editor UUID is provided.

- **Kind:** final class
- **Source:** `src/Exceptions/InvalidEditorIDException.php`
- **Extends:** `Exception`
- **Implements:** `Stringable`, `Throwable`

#### `LakM\Commenter\Exceptions\InvalidEditorIDException::make()`

```php
public static function make(): static
```

Create an exception describing the invalid editor ID.

**Returns:** `static`

### `LakM\Commenter\Exceptions\InvalidModelException`

Thrown when a model does not implement the required Commenter contract.

- **Kind:** final class
- **Source:** `src/Exceptions/InvalidModelException.php`
- **Extends:** `Exception`
- **Implements:** `Stringable`, `Throwable`

#### `LakM\Commenter\Exceptions\InvalidModelException::make()`

```php
public static function make(string $message): static
```

Create an exception with the given message.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `string` | — | — |

**Returns:** `static`

### `LakM\Commenter\Exceptions\ReplyLimitExceededException`

Thrown when a reply limit is exceeded.

- **Kind:** final class
- **Source:** `src/Exceptions/ReplyLimitExceededException.php`
- **Extends:** `Exception`
- **Implements:** `Stringable`, `Throwable`

#### `LakM\Commenter\Exceptions\ReplyLimitExceededException::make()`

```php
public static function make(?int $limit): static
```

Create an exception for the given reply limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$limit` | `?int` | — | — |

**Returns:** `static`

### `LakM\Commenter\GuestModeRateLimiter`

Rate limits guest verification link requests by email address.

- **Kind:** final class
- **Source:** `src/GuestModeRateLimiter.php`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `static $decaySeconds` | — | `60` | Decay window in seconds for link rate limiting. |
| `static $maxAttempts` | — | `3` | Maximum verification link attempts per decay window. |

#### `LakM\Commenter\GuestModeRateLimiter::limiter()`

```php
public static function limiter(string $email)
```

Attempt to send a verification link under the configured rate limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$email` | `string` | — | — |

### `LakM\Commenter\Helpers`

Static helper methods for model validation, guards, themes, pins, reactions, and view names.

- **Kind:** class
- **Source:** `src/Helpers.php`

#### `LakM\Commenter\Helpers::checkCommentableModelValidity()`

```php
public static function checkCommentableModelValidity(
    Illuminate\Database\Eloquent\Model $model,
): bool
```

Ensure a model implements `CommentableContract`.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `Illuminate\Database\Eloquent\Model` | — | — |

**Returns:** `bool`

**Throws:**

- `\Throwable`

#### `LakM\Commenter\Helpers::checkCommenterModelValidity()`

```php
public static function checkCommenterModelValidity(
    Illuminate\Contracts\Auth\Authenticatable $model,
): bool
```

Ensure a model implements `CommenterContract`.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `Illuminate\Contracts\Auth\Authenticatable` | — | — |

**Returns:** `bool`

**Throws:**

- `\Throwable`

#### `LakM\Commenter\Helpers::isDefaultTheme()`

```php
public static function isDefaultTheme(): bool
```

Check whether the default theme is configured.

**Returns:** `bool`

#### `LakM\Commenter\Helpers::isGithubTheme()`

```php
public static function isGithubTheme(): bool
```

Check whether the GitHub theme is configured.

**Returns:** `bool`

#### `LakM\Commenter\Helpers::isModernTheme()`

```php
public static function isModernTheme(): bool
```

Check whether the modern theme is configured.

**Returns:** `bool`

#### `LakM\Commenter\Helpers::getAuthGuard()`

```php
public static function getAuthGuard(): Illuminate\Contracts\Auth\StatefulGuard
```

Get the active auth guard, including the guest guard when secure guest mode is enabled.

**Returns:** `Illuminate\Contracts\Auth\StatefulGuard`

#### `LakM\Commenter\Helpers::canPinMsg()`

```php
public static function canPinMsg(
    LakM\Commenter\Contracts\CommentableContract $commentable,
    LakM\Commenter\Models\Message $msg,
): bool
```

Check whether the current user can pin the given message and whether pinning is enabled.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$commentable` | `LakM\Commenter\Contracts\CommentableContract` | — | — |
| `$msg` | `LakM\Commenter\Models\Message` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Helpers::getReactionEmoji()`

```php
public static function getReactionEmoji(string $reaction, bool $isFilled = false): ?string
```

Get the configured emoji for a reaction type.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$reaction` | `string` | — | — |
| `$isFilled` | `bool` | `false` | — |

**Returns:** `?string`

#### `LakM\Commenter\Helpers::getLivewireViewString()`

```php
public static function getLivewireViewString(string $viewName): string
```

Build the package view name for a Livewire view.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$viewName` | `string` | — | — |

**Returns:** `view-string`

### `LakM\Commenter\ModelResolver`

Resolves configured Commenter model classes and query instances.

- **Kind:** final class
- **Source:** `src/ModelResolver.php`

#### `LakM\Commenter\ModelResolver::commentClass()`

```php
public static function commentClass(): string
```

Get the configured comment model class name.

**Returns:** `class-string`

#### `LakM\Commenter\ModelResolver::commentModel()`

```php
public static function commentModel(): LakM\Commenter\Models\Comment
```

Get a new comment model instance from the container.

**Returns:** `LakM\Commenter\Models\Comment`

#### `LakM\Commenter\ModelResolver::commentQuery()`

```php
public static function commentQuery(): Illuminate\Database\Eloquent\Builder
```

Get a new query for the configured comment model.

**Returns:** `MessageBuilder<Comment>`

#### `LakM\Commenter\ModelResolver::replyClass()`

```php
public static function replyClass(): string
```

Get the reply model class name.

**Returns:** `class-string`

#### `LakM\Commenter\ModelResolver::replyModel()`

```php
public static function replyModel(): LakM\Commenter\Models\Reply
```

Get a new reply model instance from the container.

**Returns:** `LakM\Commenter\Models\Reply`

#### `LakM\Commenter\ModelResolver::replyQuery()`

```php
public static function replyQuery(): Illuminate\Database\Eloquent\Builder
```

Get a new query for the reply model.

**Returns:** `MessageBuilder<Reply>`

#### `LakM\Commenter\ModelResolver::guestClass()`

```php
public static function guestClass(): string
```

Get the configured guest model class name.

**Returns:** `class-string`

#### `LakM\Commenter\ModelResolver::guestModel()`

```php
public static function guestModel(): LakM\Commenter\Models\Guest
```

Get a new guest model instance from the container.

**Returns:** `LakM\Commenter\Models\Guest`

#### `LakM\Commenter\ModelResolver::guestQuery()`

```php
public static function guestQuery(): Illuminate\Database\Eloquent\Builder
```

Get a new query for the guest model.

**Returns:** `Illuminate\Database\Eloquent\Builder`

#### `LakM\Commenter\ModelResolver::reactionClass()`

```php
public static function reactionClass(): string
```

Get the configured reaction model class name.

**Returns:** `class-string`

#### `LakM\Commenter\ModelResolver::reactionModel()`

```php
public static function reactionModel(): LakM\Commenter\Models\Reaction
```

Get a new reaction model instance from the container.

**Returns:** `LakM\Commenter\Models\Reaction`

#### `LakM\Commenter\ModelResolver::reactionQuery()`

```php
public static function reactionQuery(): Illuminate\Database\Eloquent\Builder
```

Get a new query for the reaction model.

**Returns:** `Illuminate\Database\Eloquent\Builder`

#### `LakM\Commenter\ModelResolver::userClass()`

```php
public static function userClass(): string
```

Get the configured commenter user model class name.

**Returns:** `class-string`

#### `LakM\Commenter\ModelResolver::userModel()`

```php
public static function userModel(): Illuminate\Foundation\Auth\User
```

Get a new user model instance from the container.

**Returns:** `Illuminate\Foundation\Auth\User`

#### `LakM\Commenter\ModelResolver::userQuery()`

```php
public static function userQuery(): Illuminate\Database\Eloquent\Builder
```

Get a new query for the commenter user model.

**Returns:** `Illuminate\Database\Eloquent\Builder`

### `LakM\Commenter\Purifier`

Sanitizes user-supplied HTML into a safe, allowed subset of tags.

- **Kind:** class
- **Source:** `src/Purifier.php`

#### `LakM\Commenter\Purifier::clean()`

```php
public static function clean(mixed $value): mixed
```

Sanitize a string or array of strings for safe HTML output.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$value` | `mixed` | — | — |

**Returns:** `mixed`

### `LakM\Commenter\ValidationRules`

Resolves validation rules for creating and updating comments, with customizable callbacks.

- **Kind:** class
- **Source:** `src/ValidationRules.php`

#### `LakM\Commenter\ValidationRules::get()`

```php
public static function get(Illuminate\Database\Eloquent\Model $model, string $type): array
```

Get validation rules for a `create` or `update` operation.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `Model` | — | — |
| `$type` | `string` | — | — |

**Returns:** `array|array[]`

#### `LakM\Commenter\ValidationRules::createCommentUsing()`

```php
public static function createCommentUsing(callable $callable): void
```

Register a custom callback for comment creation validation rules.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$callable` | `callable` | — | — |

**Returns:** `void`

#### `LakM\Commenter\ValidationRules::updateCommentUsing()`

```php
public static function updateCommentUsing(callable $callable): void
```

Register a custom callback for comment update validation rules.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$callable` | `callable` | — | — |

**Returns:** `void`
