---
description: "Commentable and Commenter model traits and helper concerns."
---

# Traits

Commenter uses two main model traits plus smaller helper concerns.

## Commentable

Add `LakM\Commenter\Concerns\Commentable` and implement `LakM\Commenter\Contracts\CommentableContract` on models that can receive comments.

```php
use LakM\Commenter\Concerns\Commentable;
use LakM\Commenter\Contracts\CommentableContract;

class Post extends Model implements CommentableContract
{
    use Commentable;
}
```

The trait adds:

- `comments()` — a `MorphMany` relationship to the configured comment model.
- `authCheck()`, `getAuthGuard()`, `getAuthUser()` — guard and user resolution.
- `canCreateComment()`, `canEditComment()`, `canDeleteComment()` — permission checks wired to Commenter gates.
- `guestModeEnabled()`, `approvalRequired()`, `paginationEnabled()` — behavior flags.
- `limitExceeded()`, `checkLimitForGuest()`, `checkLimitForAuthUser()`, `getCommentLimit()` — comment limit checks.
- `getCommentsSortOrder()`, `getRepliesSortOrder()` — default sort order resolution.

### Per-model overrides

Declare these properties on your model to override configuration for that model only:

```php
class Post extends Model implements CommentableContract
{
    use Commentable;

    public bool $guestMode = false;
    public ?int $commentLimit = 5;
    public bool $approvalRequired = true;
    public ?\LakM\Commenter\Enums\Sort $commmentsSortOrder = \LakM\Commenter\Enums\Sort::LATEST;
    public ?\LakM\Commenter\Enums\Sort $repliesSortOrder = \LakM\Commenter\Enums\Sort::OLDEST;
}
```

> **Note:** The property name for the comments sort order is spelled `$commmentsSortOrder` (with three `m`s) to match the trait implementation.

You can also define these hook methods on your model to customize permission checks:

- `commentCanCreate(?Authenticatable $user = null): bool`
- `commentCanEdit(Comment $comment): bool`

When present, the trait delegates `canCreateComment()` to `commentCanCreate()` and `canEditComment()` / `canDeleteComment()` to `commentCanEdit()`.

### Comment limits

`commenter.limit` sets the default limit (`null` means unlimited). The `commentLimit` property overrides it per model. When a limit is reached, `canCreateComment()` throws `CommentLimitExceededException`.

## Commenter

Add `LakM\Commenter\Concerns\Commenter` and implement `LakM\Commenter\Contracts\CommenterContract` on your user model. The guest model also uses this trait.

```php
use LakM\Commenter\Concerns\Commenter;
use LakM\Commenter\Contracts\CommenterContract;

class User extends Model implements CommenterContract
{
    use Commenter;
}
```

The trait adds:

- `comments()` — a `MorphMany` relationship to the configured comment model.
- `name()`, `email()` — read from `commenter.user_name_column` and `commenter.user_email_column`.
- `photoUrl()` — resolves the profile photo through `HasProfilePhoto`.
- `profileUrl()` — reads the configured `commenter.profile_url_column` if set.
- Relationships/reaction helpers from `HasProfilePhoto` and `HasReactions`.

```php
$user->name();
$user->email();
$user->photoUrl();
$user->profileUrl();
```

## Helper traits

- `LakM\Commenter\Models\Concerns\HasOwner` — adds `ownerName(bool $isAuthMode)` used by messages and reactions to resolve the owner display name, with `commenter.replace_null_name` as fallback.
- `LakM\Commenter\Models\Concerns\HasProfilePhoto` — adds `ownerPhotoUrl()`, which reads `commenter.profile_photo.url_column`, then the configured default URL, then Gravatar.
- `LakM\Commenter\Models\Concerns\HasReactions` — adds `reactions()` (a `MorphMany` relationship) to models that can own reactions.

## API Reference

### `LakM\Commenter\Concerns\Commentable`

Trait for commentable Eloquent models. Adds the comments relationship and authorization/limit helpers.

- **Kind:** trait
- **Source:** `src/Concerns/Commentable.php`

#### `LakM\Commenter\Concerns\Commentable::comments()`

```php
public function comments(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get all comments attached to this model.

**Returns:** `MorphMany<Comment>`

#### `LakM\Commenter\Concerns\Commentable::authCheck()`

```php
public function authCheck(): bool
```

Check whether the configured auth guard has an authenticated user.

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::getAuthGuard()`

```php
public function getAuthGuard(): string
```

Get the auth guard used for commenter authentication.

**Returns:** `string`

#### `LakM\Commenter\Concerns\Commentable::canCreateComment()`

```php
public function canCreateComment(?Illuminate\Contracts\Auth\Authenticatable $user = null): bool
```

Determine if a comment can be created for this model, enforcing limits and permissions.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | `null` | — |

**Returns:** `bool`

**Throws:**

- `\Throwable`

#### `LakM\Commenter\Concerns\Commentable::guestModeEnabled()`

```php
public function guestModeEnabled(): bool
```

Determine if guest mode is enabled for this model through its property or config.

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::limitExceeded()`

```php
public function limitExceeded(?Illuminate\Contracts\Auth\Authenticatable $user = null): bool
```

Check whether the comment limit has been reached for the given user or guest.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | `null` | — |

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::paginationEnabled()`

```php
public function paginationEnabled(): bool
```

Check whether comment pagination is enabled.

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::checkLimitForGuest()`

```php
public function checkLimitForGuest(int $limit): bool
```

Check whether the guest comment count has reached the given limit.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$limit` | `int` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::checkLimitForAuthUser()`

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

#### `LakM\Commenter\Concerns\Commentable::getCommentLimit()`

```php
public function getCommentLimit(): ?int
```

Get the comment limit for this model from the model property or config.

**Returns:** `?int`

#### `LakM\Commenter\Concerns\Commentable::approvalRequired()`

```php
public function approvalRequired(): bool
```

Check whether comments require approval for this model.

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::getAuthUser()`

```php
public function getAuthUser(): ?Illuminate\Contracts\Auth\Authenticatable
```

Resolve and validate the currently authenticated commenter for this model.

**Returns:** `?Illuminate\Contracts\Auth\Authenticatable`

**Throws:**

- `\Throwable`

#### `LakM\Commenter\Concerns\Commentable::getCommentsSortOrder()`

```php
public function getCommentsSortOrder(): LakM\Commenter\Enums\Sort
```

Get the default comment sort order, honoring the model property and config.

**Returns:** `LakM\Commenter\Enums\Sort`

#### `LakM\Commenter\Concerns\Commentable::getRepliesSortOrder()`

```php
public function getRepliesSortOrder(): LakM\Commenter\Enums\Sort
```

Get the default reply sort order, honoring the model property and config.

**Returns:** `LakM\Commenter\Enums\Sort`

#### `LakM\Commenter\Concerns\Commentable::canEditComment()`

```php
public function canEditComment(LakM\Commenter\Models\Comment $comment): bool
```

Determine if the given comment can be edited from this model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |

**Returns:** `bool`

#### `LakM\Commenter\Concerns\Commentable::canDeleteComment()`

```php
public function canDeleteComment(LakM\Commenter\Models\Comment $comment): bool
```

Determine if the given comment can be deleted from this model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$comment` | `LakM\Commenter\Models\Comment` | — | — |

**Returns:** `bool`

### `LakM\Commenter\Concerns\Commenter`

Trait for commenter models such as `User`. Connects models to comments, reactions, and profile attributes.

- **Kind:** trait
- **Source:** `src/Concerns/Commenter.php`
- **Uses traits:** `LakM\Commenter\Models\Concerns\HasProfilePhoto`, `LakM\Commenter\Models\Concerns\HasReactions`

#### `LakM\Commenter\Concerns\Commenter::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Concerns\Commenter::reactions()`

```php
public function reactions(): Illuminate\Database\Eloquent\Relations\MorphMany
```

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`

#### `LakM\Commenter\Concerns\Commenter::comments()`

```php
public function comments(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get all comments written by this model.

**Returns:** `MorphMany<Comment, $this>`

#### `LakM\Commenter\Concerns\Commenter::profileUrl()`

```php
public function profileUrl(): ?string
```

Get the profile URL from the column configured by `profile_url_column`.

**Returns:** `?string`

#### `LakM\Commenter\Concerns\Commenter::photoUrl()`

```php
public function photoUrl(): string
```

Get the profile photo URL for this model.

**Returns:** `string`

#### `LakM\Commenter\Concerns\Commenter::name()`

```php
public function name(): string
```

Get the display name from the configured user name column.

**Returns:** `string`

#### `LakM\Commenter\Concerns\Commenter::email()`

```php
public function email(): string
```

Get the email address from the configured user email column.

**Returns:** `string`

### `LakM\Commenter\Models\Concerns\HasOwner`

Resolves the display name of a message or reaction owner.

- **Kind:** trait
- **Source:** `src/Models/Concerns/HasOwner.php`

#### `LakM\Commenter\Models\Concerns\HasOwner::ownerName()`

```php
public function ownerName(bool $isAuthMode): string
```

Get the owner name, falling back to the configured replacement value.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$isAuthMode` | `bool` | — | — |

**Returns:** `string`

### `LakM\Commenter\Models\Concerns\HasProfilePhoto`

Resolves owner profile photo URLs, falling back to Gravatar.

- **Kind:** trait
- **Source:** `src/Models/Concerns/HasProfilePhoto.php`

#### `LakM\Commenter\Models\Concerns\HasProfilePhoto::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

Resolve the owner's profile photo URL from config, the owner model, or Gravatar.

**Returns:** `string`

### `LakM\Commenter\Models\Concerns\HasReactions`

Adds a polymorphic reactions relationship to a model.

- **Kind:** trait
- **Source:** `src/Models/Concerns/HasReactions.php`

#### `LakM\Commenter\Models\Concerns\HasReactions::reactions()`

```php
public function reactions(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get all reactions owned by this model.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`
