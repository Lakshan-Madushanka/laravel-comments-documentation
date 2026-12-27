---
description: "Custom Eloquent query builders used by Commenter models."
---

# Builders

Commenter extends Laravel's Eloquent builder with two custom builders. Both are returned automatically by the corresponding model's `query()` method, so you normally do not instantiate them yourself.

## MessageBuilder

`Comment` and `Reply` (through `Message`) return `LakM\Commenter\Builders\MessageBuilder`. It adds helpers for approval, ownership, pinning, and eager-loading viewer reactions.

```php
use LakM\Commenter\ModelResolver;

$comments = ModelResolver::commentQuery()
    ->approved()
    ->isPinned()
    ->withOwnerReactions($post)
    ->get();
```

### Approval

- `approved()` — shorthand for `where('approved', true)`.
- `checkApproval($relatedModel)` — adds the approved constraint only when `$relatedModel->approvalRequired()` is `true`.

### Ownership filters

- `currentUserFilter($relatedModel, $filter)` — applies the `own` filter. In guest mode it calls `currentGuest()`; in auth mode it calls `currentUser($relatedModel->getAuthUser())`.
- `currentUser($user)` — messages authored by the given user.
- `currentGuest()` — messages authored by the current guest. In secure guest mode it matches the logged-in secure guest; otherwise it matches the guest record for the current request IP.
- `guest()` — all messages authored by any guest.

### Other helpers

- `withOwnerReactions($relatedModel)` — eager-loads `ownerReactions` filtered for auth or guest mode based on the model.
- `isPinned()` — only pinned messages.

The PHPDoc declares `whereApproved(bool $value)` and `whereType(string $value)` as magic methods forwarded to Eloquent's `where*` dynamic methods.

## ReactionBuilder

`Reaction` returns `LakM\Commenter\Builders\ReactionBuilder`. It adds viewer mode helpers and forwards `whereApproved` / `whereType`.

```php
use LakM\Commenter\ModelResolver;

$guestReaction = ModelResolver::reactionQuery()
    ->whereType('like')
    ->guestMode()
    ->first();

$authReactions = ModelResolver::reactionQuery()
    ->checkMode(authMode: true)
    ->get();
```

- `checkMode(bool $authMode)` — calls `authMode()` when `true`, otherwise `guestMode()`.
- `authMode()` — reactions whose owner is the currently authenticated user.
- `guestMode()` — reactions whose owner is the secure guest (when secure guest mode is enabled) or the guest for the current request IP.

> **Note:** `authMode()` reads the default Laravel auth guard (`Auth::user()`), while `guestMode()` reads the guest model matching the current request. Use these helpers inside an authenticated request or pass explicit owner conditions for background jobs.

## API Reference

### `LakM\Commenter\Builders\MessageBuilder`

Eloquent query builder for messages with owner, reaction, approval, and pinning helpers.

- **Kind:** class
- **Source:** `src/Builders/MessageBuilder.php`
- **Extends:** `Illuminate\Database\Eloquent\Builder`
- **Implements:** `Illuminate\Contracts\Database\Eloquent\Builder`, `Illuminate\Contracts\Database\Query\Builder`

#### `LakM\Commenter\Builders\MessageBuilder::approved()`

```php
public function approved(): static
```

Limit the query to approved messages.

**Returns:** `static`

#### `LakM\Commenter\Builders\MessageBuilder::checkApproval()`

```php
public function checkApproval(Illuminate\Database\Eloquent\Model $relatedModel): self
```

Apply approval filtering when the related model requires it.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |

**Returns:** `MessageBuilder<Message>`

#### `LakM\Commenter\Builders\MessageBuilder::withOwnerReactions()`

```php
public function withOwnerReactions(Illuminate\Database\Eloquent\Model $relatedModel): self
```

Eager-load reactions owned by the current viewer.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |

**Returns:** `MessageBuilder<Message>`

#### `LakM\Commenter\Builders\MessageBuilder::currentUserFilter()`

```php
public function currentUserFilter(
    Illuminate\Database\Eloquent\Model $relatedModel,
    string $filter,
): self
```

Filter messages by the current user or guest when the `own` filter is active.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$filter` | `string` | — | — |

**Returns:** `MessageBuilder<Message>`

#### `LakM\Commenter\Builders\MessageBuilder::guest()`

```php
public function guest(): self
```

Limit the query to messages authored by guests.

**Returns:** `self`

#### `LakM\Commenter\Builders\MessageBuilder::currentGuest()`

```php
public function currentGuest(): self
```

Limit the query to messages authored by the current guest.

**Returns:** `MessageBuilder<Message>`

#### `LakM\Commenter\Builders\MessageBuilder::currentUser()`

```php
public function currentUser(
    Illuminate\Contracts\Auth\Authenticatable|Illuminate\Foundation\Auth\User $user,
): self
```

Limit the query to messages authored by the given user.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `Authenticatable|User` | — | — |

**Returns:** `MessageBuilder`

#### `LakM\Commenter\Builders\MessageBuilder::isPinned()`

```php
public function isPinned(): self
```

Limit the query to pinned messages.

**Returns:** `MessageBuilder`

#### Magic Methods

- `MessageBuilder whereApproved(bool $value)`
- `MessageBuilder whereType(string $value)`

### `LakM\Commenter\Builders\ReactionBuilder`

Eloquent query builder for reactions with auth/guest and reaction type helpers.

- **Kind:** class
- **Source:** `src/Builders/ReactionBuilder.php`
- **Extends:** `Illuminate\Database\Eloquent\Builder`
- **Implements:** `Illuminate\Contracts\Database\Eloquent\Builder`, `Illuminate\Contracts\Database\Query\Builder`

#### `LakM\Commenter\Builders\ReactionBuilder::checkMode()`

```php
public function checkMode(bool $authMode): self
```

Filter reactions by auth or guest mode.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$authMode` | `bool` | — | — |

**Returns:** `ReactionBuilder<Reaction>`

#### `LakM\Commenter\Builders\ReactionBuilder::guestMode()`

```php
public function guestMode(): self
```

Limit the query to reactions owned by the current guest.

**Returns:** `ReactionBuilder<Reaction>`

#### `LakM\Commenter\Builders\ReactionBuilder::authMode()`

```php
public function authMode(): self
```

Limit the query to reactions owned by the authenticated user.

**Returns:** `ReactionBuilder<Reaction>`

#### Magic Methods

- `ReactionBuilder whereApproved(bool $value)`
- `ReactionBuilder whereType(string $value)`
- `static ReactionBuilder query()`
- `static ReactionBuilder newQuery()`
