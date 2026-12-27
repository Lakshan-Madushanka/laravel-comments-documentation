---
description: "Comment, reply, reaction, guest, and message models."
---

# Models

Commenter ships five models. Resolve them through `LakM\Commenter\ModelResolver` or the configuration keys below so custom models are respected.

| Model | Config key | Default | Notes |
| --- | --- | --- | --- |
| `Message` | — | `LakM\Commenter\Models\Message` | Base class for comments and replies |
| `Comment` | `commenter.model` | `LakM\Commenter\Models\Comment` | Must extend `Comment` |
| `Reply` | — | `LakM\Commenter\Models\Reply` | Stored in the same table as comments via `reply_id` / `reply_type` |
| `Reaction` | `commenter.reaction_model` | `LakM\Commenter\Models\Reaction` | Must extend `Reaction` |
| `Guest` | `commenter.guest_model` | `LakM\Commenter\Models\Guest` | Must extend `Guest`; implements `CommenterContract` |
| `User` | `commenter.user_model` | `App\Models\User` | Must implement `CommenterContract` |

## Custom models

Create a subclass and update `config/commenter.php`:

```php
// app/Models/Comment.php
namespace App\Models;

use LakM\Commenter\Models\Comment as BaseComment;

class Comment extends BaseComment
{
    //
}
```

```php
// config/commenter.php
'model' => App\Models\Comment::class,
'reaction_model' => App\Models\Reaction::class,
'guest_model' => App\Models\Guest::class,
'user_model' => App\Models\User::class,
```

## Message (base model)

`Message` holds shared message behavior:

- `getTable()` resolves the table from the configured comment model.
- Casts `approved` and `is_pinned` to booleans.
- `commenter()` — `MorphTo` owner (user or guest).
- `replies()` — `MorphMany` replies.
- `reactions()`, `ownerReactions()` — `HasMany` reactions.
- `repliesCount` scope — adds a `replies_count` subquery.
- `isEdited()` — compares `created_at` and `updated_at`.
- Uses `MessageBuilder` through `newEloquentBuilder()`.

## Comment

`Comment` extends `Message` and represents a top-level comment.

- `commentable()` — the model that owns the comment.
- `replyReactions()` — reactions on the comment's replies.
- `addScore` scope — adds a computed `score` column based on reactions, replies, and dislikes.
- Fillable: `text`, `commenter_type`, `commenter_id`, `approved`.

```php
use LakM\Commenter\Models\Comment;

$comments = Comment::query()
    ->addScore()
    ->withCount('replies')
    ->latest()
    ->get();
```

## Reply

`Reply` extends `Message` and is stored in the same table using the `reply` morph columns.

- `comment()` — the parent comment (`belongsTo` via `reply_id`).
- `commentable()` — the model the reply belongs to via the `reply` morph.
- Fillable: `commenter_type`, `commenter_id`, `text`, `approved`, `reply_id`.

```php
$reply->comment;       // parent Comment
$comment->replies;     // collection of Reply models
```

## Reaction

`Reaction` stores a single reaction record.

- `owner()` — `MorphTo` owner (user or guest).
- `user()` — `BelongsTo` the configured user model.
- Fillable: `comment_id`, `type`, `owner_id`, `owner_type`.
- Uses `ReactionBuilder` through `newEloquentBuilder()`.

## Guest

`Guest` extends Laravel's authenticatable user model and implements `CommenterContract`.

- Uses the `Commenter` trait, so `comments()`, `name()`, `email()`, `photoUrl()`, and related helpers are available.
- `createOrUpdate` scope creates or updates a guest for the current request IP from `GuestData`.
- Fillable: `name`, `email`, `ip_address`.

## Database columns

The published migrations create:

- `comments` table: `text`, `approved`, `is_pinned`, `commentable_type` / `commentable_id`, `commenter_type` / `commenter_id`, `reply_type` / `reply_id`, timestamps.
- `reactions` table: `type`, `comment_id`, `owner_type` / `owner_id`, timestamps.
- `guests` table: `name`, `email`, `ip_address`, timestamps.

Check the migration stubs in `database/migrations` for the exact schema and indexes.

## API Reference

### `LakM\Commenter\Models\Comment`

Comment model stored in the configured comments table alongside replies.

- **Kind:** class
- **Source:** `src/Models/Comment.php`
- **Extends:** `LakM\Commenter\Models\Message`
- **Implements:** `ArrayAccess`, `Illuminate\Contracts\Broadcasting\HasBroadcastChannel`, `Illuminate\Contracts\Queue\QueueableEntity`, `Illuminate\Contracts\Routing\UrlRoutable`, `Illuminate\Contracts\Support\Arrayable`, `Illuminate\Contracts\Support\CanBeEscapedWhenCastToString`, `Illuminate\Contracts\Support\Jsonable`, `JsonSerializable`, `Stringable`
- **Uses traits:** `LakM\Commenter\Models\Concerns\HasOwner`, `LakM\Commenter\Models\Concerns\HasProfilePhoto`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$table` | — | `'comments'` | — |

#### `LakM\Commenter\Models\Comment::ownerName()`

```php
public function ownerName(bool $isAuthMode): string
```

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$isAuthMode` | `bool` | — | — |

**Returns:** `string`

#### `LakM\Commenter\Models\Comment::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Comment::commentable()`

```php
public function commentable(): Illuminate\Database\Eloquent\Relations\MorphTo
```

Get the model this comment belongs to.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphTo`

#### `LakM\Commenter\Models\Comment::replyReactions()`

```php
public function replyReactions(): Illuminate\Database\Eloquent\Relations\HasManyThrough
```

Get reactions left on replies belonging to this comment.

**Returns:** `Illuminate\Database\Eloquent\Relations\HasManyThrough`

#### `LakM\Commenter\Models\Comment::scopeAddScore()`

```php
public function scopeAddScore(
    Illuminate\Database\Eloquent\Builder $query,
): Illuminate\Database\Eloquent\Builder
```

Add a computed `score` column based on reactions and replies.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$query` | `Illuminate\Database\Eloquent\Builder` | — | — |

**Returns:** `Illuminate\Database\Eloquent\Builder`

#### Magic Properties

| Property | Type | Description |
| --- | --- | --- |
| `$text` | `string` | — |
| `$guest_name` | `string` | — |
| `$guest_email` | `string` | — |
| `$ip_address` | `string` | — |
| `$approved` | `bool` | — |
| `$created_at` | `Carbon` | — |
| `$updated_at` | `Carbon` | — |

#### Magic Methods

- `static MessageBuilder<Comment> query()`
- `Builder addScore()`
- `ReactionBuilder reactions()`

### `LakM\Commenter\Models\Guest`

Guest commenter model used when guest mode is enabled.

- **Kind:** class
- **Source:** `src/Models/Guest.php`
- **Extends:** `Illuminate\Foundation\Auth\User`
- **Implements:** `ArrayAccess`, `Illuminate\Contracts\Auth\Access\Authorizable`, `Illuminate\Contracts\Auth\Authenticatable`, `Illuminate\Contracts\Auth\CanResetPassword`, `Illuminate\Contracts\Broadcasting\HasBroadcastChannel`, `Illuminate\Contracts\Queue\QueueableEntity`, `Illuminate\Contracts\Routing\UrlRoutable`, `Illuminate\Contracts\Support\Arrayable`, `Illuminate\Contracts\Support\CanBeEscapedWhenCastToString`, `Illuminate\Contracts\Support\Jsonable`, `JsonSerializable`, `LakM\Commenter\Contracts\CommenterContract`, `Stringable`
- **Uses traits:** `LakM\Commenter\Concerns\Commenter`

#### `LakM\Commenter\Models\Guest::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Guest::reactions()`

```php
public function reactions(): Illuminate\Database\Eloquent\Relations\MorphMany
```

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`

#### `LakM\Commenter\Models\Guest::comments()`

```php
public function comments(): Illuminate\Database\Eloquent\Relations\MorphMany
```

**Returns:** `MorphMany<Comment, $this>`

#### `LakM\Commenter\Models\Guest::profileUrl()`

```php
public function profileUrl(): ?string
```

**Returns:** `?string`

#### `LakM\Commenter\Models\Guest::scopeCreateOrUpdate()`

```php
public function scopeCreateOrUpdate(
    Illuminate\Database\Eloquent\Builder $builder,
    LakM\Commenter\Data\GuestData $data,
): Illuminate\Database\Eloquent\Model
```

Create or update the guest for the current request IP, or return the secure guest session user.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$builder` | `Illuminate\Database\Eloquent\Builder` | — | — |
| `$data` | `LakM\Commenter\Data\GuestData` | — | — |

**Returns:** `Illuminate\Database\Eloquent\Model`

#### `LakM\Commenter\Models\Guest::photoUrl()`

```php
public function photoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Guest::name()`

```php
public function name(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Guest::email()`

```php
public function email(): string
```

**Returns:** `string`

#### Magic Properties

| Property | Type | Description |
| --- | --- | --- |
| `$name` | `string` | — |
| `$email` | `string` | — |
| `$ip_address` | `string` | — |
| `$created_at` | `Carbon` | — |
| `$updated_at` | `Carbon` | — |

#### Magic Methods

- `static Model createOrUpdate(GuestData $data)`

### `LakM\Commenter\Models\Message`

Base model for comments and replies. Provides shared relationships, casts, and query scopes.

- **Kind:** class
- **Source:** `src/Models/Message.php`
- **Extends:** `Illuminate\Database\Eloquent\Model`
- **Implements:** `ArrayAccess`, `Illuminate\Contracts\Broadcasting\HasBroadcastChannel`, `Illuminate\Contracts\Queue\QueueableEntity`, `Illuminate\Contracts\Routing\UrlRoutable`, `Illuminate\Contracts\Support\Arrayable`, `Illuminate\Contracts\Support\CanBeEscapedWhenCastToString`, `Illuminate\Contracts\Support\Jsonable`, `JsonSerializable`, `Stringable`
- **Uses traits:** `LakM\Commenter\Models\Concerns\HasOwner`, `LakM\Commenter\Models\Concerns\HasProfilePhoto`

#### `LakM\Commenter\Models\Message::ownerName()`

```php
public function ownerName(bool $isAuthMode): string
```

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$isAuthMode` | `bool` | — | — |

**Returns:** `string`

#### `LakM\Commenter\Models\Message::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Message::getTable()`

```php
public function getTable()
```

Get the table name from the configured comment model.

#### `LakM\Commenter\Models\Message::newEloquentBuilder()`

```php
public function newEloquentBuilder($query): LakM\Commenter\Builders\MessageBuilder
```

Return the custom `MessageBuilder` for message queries.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$query` | `Builder` | — | — |

**Returns:** `MessageBuilder<Message>`

#### `LakM\Commenter\Models\Message::scopeRepliesCount()`

```php
public function scopeRepliesCount(
    Illuminate\Database\Eloquent\Builder $query,
): Illuminate\Database\Eloquent\Builder
```

Add a `replies_count` subquery column to the query.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$query` | `Illuminate\Database\Eloquent\Builder` | — | — |

**Returns:** `Illuminate\Database\Eloquent\Builder`

#### `LakM\Commenter\Models\Message::isEdited()`

```php
public function isEdited(): bool
```

Determine if the message has been modified since it was created.

**Returns:** `bool`

#### `LakM\Commenter\Models\Message::commenter()`

```php
public function commenter(): Illuminate\Database\Eloquent\Relations\MorphTo
```

Get the user or guest who authored the message.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphTo`

#### `LakM\Commenter\Models\Message::replies()`

```php
public function replies(): Illuminate\Database\Eloquent\Relations\MorphMany
```

Get the replies attached to the message.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphMany`

#### `LakM\Commenter\Models\Message::reactions()`

```php
public function reactions(): Illuminate\Database\Eloquent\Relations\HasMany
```

Get all reactions for the message.

**Returns:** `HasMany<Reaction, $this>`

#### `LakM\Commenter\Models\Message::ownerReactions()`

```php
public function ownerReactions(): Illuminate\Database\Eloquent\Relations\HasMany
```

Get the current viewer's reactions for the message.

**Returns:** `HasMany<Reaction, $this>`

#### Magic Properties

| Property | Type | Description |
| --- | --- | --- |
| `$text` | `string` | — |
| `$guest_name` | `string` | — |
| `$guest_email` | `string` | — |
| `$ip_address` | `string` | — |
| `$approved` | `bool` | — |
| `$is_pinned` | `bool` | — |
| `$created_at` | `Carbon` | — |
| `$updated_at` | `Carbon` | — |
| `$commenter` | `(User|Guest)&CommenterContract` | — |

#### Magic Methods

- `MessageBuilder<Comment> repliesCount()`

### `LakM\Commenter\Models\Reaction`

Reaction model storing a user's or guest's reaction to a comment.

- **Kind:** class
- **Source:** `src/Models/Reaction.php`
- **Extends:** `Illuminate\Database\Eloquent\Model`
- **Implements:** `ArrayAccess`, `Illuminate\Contracts\Broadcasting\HasBroadcastChannel`, `Illuminate\Contracts\Queue\QueueableEntity`, `Illuminate\Contracts\Routing\UrlRoutable`, `Illuminate\Contracts\Support\Arrayable`, `Illuminate\Contracts\Support\CanBeEscapedWhenCastToString`, `Illuminate\Contracts\Support\Jsonable`, `JsonSerializable`, `Stringable`
- **Uses traits:** `LakM\Commenter\Models\Concerns\HasOwner`, `LakM\Commenter\Models\Concerns\HasProfilePhoto`

#### `LakM\Commenter\Models\Reaction::ownerName()`

```php
public function ownerName(bool $isAuthMode): string
```

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$isAuthMode` | `bool` | — | — |

**Returns:** `string`

#### `LakM\Commenter\Models\Reaction::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Reaction::newEloquentBuilder()`

```php
public function newEloquentBuilder($query): LakM\Commenter\Builders\ReactionBuilder
```

Return the custom `ReactionBuilder` for reaction queries.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$query` | — | — | — |

**Returns:** `ReactionBuilder<Reaction>`

#### `LakM\Commenter\Models\Reaction::user()`

```php
public function user(): Illuminate\Database\Eloquent\Relations\BelongsTo
```

Get the configured user model relation for the reaction.

**Returns:** `BelongsTo<User&CommenterContract, $this>` — *

#### `LakM\Commenter\Models\Reaction::owner()`

```php
public function owner(): Illuminate\Database\Eloquent\Relations\MorphTo
```

Get the commenter (user or guest) who owns the reaction.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphTo`

#### Magic Methods

- `static ReactionBuilder|static query()`

### `LakM\Commenter\Models\Reply`

Reply model stored in the configured comments table with a parent comment relationship.

- **Kind:** class
- **Source:** `src/Models/Reply.php`
- **Extends:** `LakM\Commenter\Models\Message`
- **Implements:** `ArrayAccess`, `Illuminate\Contracts\Broadcasting\HasBroadcastChannel`, `Illuminate\Contracts\Queue\QueueableEntity`, `Illuminate\Contracts\Routing\UrlRoutable`, `Illuminate\Contracts\Support\Arrayable`, `Illuminate\Contracts\Support\CanBeEscapedWhenCastToString`, `Illuminate\Contracts\Support\Jsonable`, `JsonSerializable`, `Stringable`
- **Uses traits:** `LakM\Commenter\Models\Concerns\HasOwner`, `LakM\Commenter\Models\Concerns\HasProfilePhoto`

#### `LakM\Commenter\Models\Reply::ownerName()`

```php
public function ownerName(bool $isAuthMode): string
```

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$isAuthMode` | `bool` | — | — |

**Returns:** `string`

#### `LakM\Commenter\Models\Reply::ownerPhotoUrl()`

```php
public function ownerPhotoUrl(): string
```

**Returns:** `string`

#### `LakM\Commenter\Models\Reply::comment()`

```php
public function comment(): Illuminate\Database\Eloquent\Relations\BelongsTo
```

Get the parent comment for this reply.

**Returns:** `Illuminate\Database\Eloquent\Relations\BelongsTo`

#### `LakM\Commenter\Models\Reply::commentable()`

```php
public function commentable(): Illuminate\Database\Eloquent\Relations\MorphTo
```

Get the model this reply belongs to through the reply morph.

**Returns:** `Illuminate\Database\Eloquent\Relations\MorphTo`

#### Magic Properties

| Property | Type | Description |
| --- | --- | --- |
| `$commenter_type` | `string` | — |
| `$commenter_id` | `mixed` | — |
| `$text` | `string` | — |
| `$guest_name` | `string` | — |
| `$guest_email` | `string` | — |
| `$ip_address` | `string` | — |
| `$approved` | `bool` | — |
| `$reply_ip` | `mixed` | — |
| `$created_at` | `Carbon` | — |
| `$updated_at` | `Carbon` | — |
