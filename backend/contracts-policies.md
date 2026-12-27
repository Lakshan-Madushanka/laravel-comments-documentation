---
description: "Contracts and authorization policies for comments and replies."
---

# Contracts & Policies

Commenter defines two model contracts and three default policies.

## Contracts

### CommentableContract

Implement `LakM\Commenter\Contracts\CommentableContract` on any model that can receive comments. The `LakM\Commenter\Concerns\Commentable` trait provides a complete implementation.

```php
use Illuminate\Database\Eloquent\Model;
use LakM\Commenter\Concerns\Commentable;
use LakM\Commenter\Contracts\CommentableContract;

class Post extends Model implements CommentableContract
{
    use Commentable;
}
```

The contract covers the comments relationship, guard/auth helpers, guest-mode and approval flags, comment limits, default sort queries, and permission helpers.

### CommenterContract

Implement `LakM\Commenter\Contracts\CommenterContract` on user and guest models. The `LakM\Commenter\Concerns\Commenter` trait provides the implementation.

```php
use Illuminate\Foundation\Auth\User as Authenticatable;
use LakM\Commenter\Concerns\Commenter;
use LakM\Commenter\Contracts\CommenterContract;

class User extends Authenticatable implements CommenterContract
{
    use Commenter;
}
```

The contract covers the `comments()` relationship, `name()`, `email()`, `photoUrl()`, and `profileUrl()`. Commenter's built-in `Guest` model already implements it.

`Helpers::checkCommentableModelValidity()` and `Helpers::checkCommenterModelValidity()` validate these contracts and throw `InvalidModelException` when a model does not implement the required interface.

## Policies

Policies are registered as Laravel gates from `config/commenter.php`:

```php
'permissions' => [
    'create-comment' => [CommentPolicy::class, 'create'],
    'update-comment' => [CommentPolicy::class, 'update'],
    'delete-comment' => [CommentPolicy::class, 'delete'],
    'create-reply' => [ReplyPolicy::class, 'create'],
    'update-reply' => [ReplyPolicy::class, 'update'],
    'delete-reply' => [ReplyPolicy::class, 'delete'],
    'pin-message' => [PinMessagePolicy::class, 'pin'],
],
```

### CommentPolicy

- `create()` — returns `true` by default.
- `update($user, $comment, $isGuestMode)` — checks ownership through the internal `CanManipulate` concern.
- `delete($user, $comment, $isGuestMode)` — checks ownership through `CanManipulate`.

### ReplyPolicy

Same structure as `CommentPolicy`, operating on `Reply` instances.

In **auth mode**, `CanManipulate` requires an authenticated user whose morph class and key match the message's `commenter_type` / `commenter_id`. In **guest mode**, secure guest sessions must match the secure guest's key and morph class; plain guest mode compares the message owner's `ip_address` with the current request IP.

### PinMessagePolicy

- `pin($user, $commentable, $msg)` — returns `false` by default. Override this policy or replace it in `commenter.permissions` to allow pinning. Pinning is also gated by `commenter.pin.enable_comment` and `commenter.pin.enable_reply`, checked by `Helpers::canPinMsg($commentable, $msg)`.

## Customizing policies

Replace the policy class and method in `config/commenter.php`:

```php
'permissions' => [
    'create-comment' => [App\Policies\CommentPolicy::class, 'create'],
    'update-comment' => [App\Policies\CommentPolicy::class, 'update'],
    'delete-comment' => [App\Policies\CommentPolicy::class, 'delete'],
    // ...
],
```

Your policy methods must keep the same signatures as the defaults if you reuse the `Commentable` / `Reply` helpers:

- `update(?Authenticatable $user, Comment $comment, bool $isGuestMode): bool`
- `delete(?Authenticatable $user, Comment $comment, bool $isGuestMode): bool`
- `pin(?Authenticatable $user, CommentableContract $commentable, Message $msg): bool`

For per-model behavior, you can also define `commentCanCreate(?Authenticatable $user = null)` or `commentCanEdit(Comment $comment)` on your commentable model; `Commentable::canCreateComment()`, `canEditComment()`, and `canDeleteComment()` delegate to those methods when they exist.

## API Reference

### `LakM\Commenter\Contracts\CommentableContract`

Contract implemented by models that can have comments.

- **Kind:** interface
- **Source:** `src/Contracts/CommentableContract.php`

#### `LakM\Commenter\Contracts\CommentableContract::comments()`

```php
public function comments(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get all comments attached to this model.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`

#### `LakM\Commenter\Contracts\CommentableContract::authCheck()`

```php
public function authCheck(): bool
```

Check whether the configured auth guard has an authenticated user.

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::getAuthGuard()`

```php
public function getAuthGuard(): string
```

Get the auth guard used for commenter authentication.

**Returns:** `string`

#### `LakM\Commenter\Contracts\CommentableContract::canCreateComment()`

```php
public function canCreateComment(?Illuminate\Contracts\Auth\Authenticatable $user = null): bool
```

Determine if a comment can be created for this model, enforcing limits and permissions.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | `null` | — |

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::guestModeEnabled()`

```php
public function guestModeEnabled(): bool
```

Determine if guest mode is enabled for this model through its property or config.

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::limitExceeded()`

```php
public function limitExceeded(?Illuminate\Contracts\Auth\Authenticatable $user = null): bool
```

Check whether the comment limit has been reached for the given user or guest.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | `null` | — |

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::paginationEnabled()`

```php
public function paginationEnabled(): bool
```

Check whether comment pagination is enabled.

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::checkLimitForGuest()`

```php
public function checkLimitForGuest(int $limit): bool
```

Check whether the guest comment count has reached the given limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$limit` | `int` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::checkLimitForAuthUser()`

```php
public function checkLimitForAuthUser(
    Illuminate\Contracts\Auth\Authenticatable $user,
    int $limit,
): bool
```

Check whether the user's comment count has reached the given limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$limit` | `int` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::getCommentLimit()`

```php
public function getCommentLimit(): ?int
```

Get the comment limit for this model from the model property or config.

**Returns:** `?int`

#### `LakM\Commenter\Contracts\CommentableContract::approvalRequired()`

```php
public function approvalRequired(): bool
```

Check whether comments require approval for this model.

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::getAuthUser()`

```php
public function getAuthUser(): ?Illuminate\Contracts\Auth\Authenticatable
```

Resolve and validate the currently authenticated commenter for this model.

**Returns:** `?Illuminate\Contracts\Auth\Authenticatable`

#### `LakM\Commenter\Contracts\CommentableContract::getCommentsSortOrder()`

```php
public function getCommentsSortOrder(): LakM\Commenter\Enums\Sort
```

Get the default comment sort order, honoring the model property and config.

**Returns:** `LakM\Commenter\Enums\Sort`

#### `LakM\Commenter\Contracts\CommentableContract::getRepliesSortOrder()`

```php
public function getRepliesSortOrder(): LakM\Commenter\Enums\Sort
```

Get the default reply sort order, honoring the model property and config.

**Returns:** `LakM\Commenter\Enums\Sort`

#### `LakM\Commenter\Contracts\CommentableContract::canEditComment()`

```php
public function canEditComment(LakM\Commenter\Models\Comment $comment): bool
```

Determine if the given comment can be edited from this model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Contracts\CommentableContract::canDeleteComment()`

```php
public function canDeleteComment(LakM\Commenter\Models\Comment $comment): bool
```

Determine if the given comment can be deleted from this model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |

**Returns:** `bool`

### `LakM\Commenter\Contracts\CommenterContract`

Contract implemented by models that can author comments.

- **Kind:** interface
- **Source:** `src/Contracts/CommenterContract.php`

#### `LakM\Commenter\Contracts\CommenterContract::comments()`

```php
public function comments(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get all comments written by this model.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`

#### `LakM\Commenter\Contracts\CommenterContract::profileUrl()`

```php
public function profileUrl(): ?string
```

Get the profile URL from the column configured by `profile_url_column`.

**Returns:** `?string`

#### `LakM\Commenter\Contracts\CommenterContract::photoUrl()`

```php
public function photoUrl(): string
```

Get the profile photo URL for this model.

**Returns:** `string`

#### `LakM\Commenter\Contracts\CommenterContract::name()`

```php
public function name(): string
```

Get the display name from the configured user name column.

**Returns:** `string`

#### `LakM\Commenter\Contracts\CommenterContract::email()`

```php
public function email(): string
```

Get the email address from the configured user email column.

**Returns:** `string`

### `LakM\Commenter\Policies\CommentPolicy`

Default policy governing comment create, update, and delete permissions.

- **Kind:** class
- **Source:** `src/Policies/CommentPolicy.php`
- **Uses traits:** `LakM\Commenter\Policies\Concerns\CanManipulate`

#### `LakM\Commenter\Policies\CommentPolicy::create()`

```php
public function create(): bool
```

Determine if the current user can create comments.

**Returns:** `bool`

#### `LakM\Commenter\Policies\CommentPolicy::update()`

```php
public function update(
    ?Illuminate\Contracts\Auth\Authenticatable $user,
    LakM\Commenter\Models\Comment $comment,
    bool $isGuestMode,
): bool
```

Determine if the user can update the given comment.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |
| `$isGuestMode` | `bool` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Policies\CommentPolicy::delete()`

```php
public function delete(
    ?Illuminate\Contracts\Auth\Authenticatable $user,
    LakM\Commenter\Models\Comment $comment,
    bool $isGuestMode,
): bool
```

Determine if the user can delete the given comment.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |
| `$isGuestMode` | `bool` | — | — |

**Returns:** `bool`

### `LakM\Commenter\Policies\PinMessagePolicy`

Default policy for pinning comments and replies. Denies by default.

- **Kind:** class
- **Source:** `src/Policies/PinMessagePolicy.php`

#### `LakM\Commenter\Policies\PinMessagePolicy::pin()`

```php
public function pin(
    ?Illuminate\Contracts\Auth\Authenticatable $user,
    LakM\Commenter\Contracts\CommentableContract $commentable,
    LakM\Commenter\Models\Message $msg,
): bool
```

Determine if the user can pin the given message.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$commentable` | `LakM\Commenter\Contracts\CommentableContract` | — | — |
| `$msg` | `LakM\Commenter\Models\Message` | — | — |

**Returns:** `bool`

### `LakM\Commenter\Policies\ReplyPolicy`

Default policy governing reply create, update, and delete permissions.

- **Kind:** class
- **Source:** `src/Policies/ReplyPolicy.php`
- **Uses traits:** `LakM\Commenter\Policies\Concerns\CanManipulate`

#### `LakM\Commenter\Policies\ReplyPolicy::create()`

```php
public function create(): bool
```

Determine if the current user can create replies.

**Returns:** `bool`

#### `LakM\Commenter\Policies\ReplyPolicy::update()`

```php
public function update(
    ?Illuminate\Contracts\Auth\Authenticatable $user,
    LakM\Commenter\Models\Reply $reply,
    bool $isGuestMode,
): bool
```

Determine if the user can update the given reply.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$reply` | `LakM\Commenter\Models\Reply` | — | — |
| `$isGuestMode` | `bool` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Policies\ReplyPolicy::delete()`

```php
public function delete(
    ?Illuminate\Contracts\Auth\Authenticatable $user,
    LakM\Commenter\Models\Reply $reply,
    bool $isGuestMode,
): bool
```

Determine if the user can delete the given reply.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |
| `$reply` | `LakM\Commenter\Models\Reply` | — | — |
| `$isGuestMode` | `bool` | — | — |

**Returns:** `bool`
