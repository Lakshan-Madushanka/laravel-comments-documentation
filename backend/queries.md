---
description: "Query comments, replies, reactions, and users from the backend."
---

# Queries

The `Queries` service contains the read logic for comments, replies, reactions, and reaction users. Resolve it through the container using the `AbstractQueries` binding so you can swap in your own implementation.

```php
use LakM\Commenter\Abstracts\AbstractQueries;

$queries = app(AbstractQueries::class);
$queries::allRelatedComments($post, 15, \LakM\Commenter\Enums\Sort::TOP);
```

You can bind a custom query class in a service provider:

```php
use App\Support\CustomQueries;
use LakM\Commenter\Abstracts\AbstractQueries;

public function register(): void
{
    $this->app->bind(AbstractQueries::class, CustomQueries::class);
}
```

`CustomQueries` should extend `AbstractQueries` and implement its abstract methods. All query methods are static; call them on the resolved instance (`$queries::method(...)`) or directly on `LakM\Commenter\Queries` for the built-in implementation.

## Comments for a model

```php
use LakM\Commenter\Abstracts\AbstractQueries;
use LakM\Commenter\Enums\Sort;

$queries = app(AbstractQueries::class);

// Returns a LengthAwarePaginator when pagination is enabled for the model, otherwise a Collection.
$comments = $queries::allRelatedComments(
    $post,
    limit: 15,
    sortBy: Sort::TOP,
    filter: '',
);

// Fetch a specific comment with the filter pipeline applied.
$comment = $queries::relatedComment($post, $commentId, 15, Sort::LATEST);

// Fetch the pinned comment or reply, if any.
$pinned = $queries::pinnedMsg($post);
```

### Sorting

Pass any `LakM\Commenter\Enums\Sort` case as `$sortBy`:

- `Sort::TOP` — highest computed `score` first
- `Sort::LATEST` — newest first
- `Sort::OLDEST` — oldest first
- `Sort::REPLIES` — most replies first

### Filtering

The `$filter` argument supports the value `'own'` to show only the current user's or guest's messages. Leave it as an empty string to show everything.

```php
$ownComments = $queries::allRelatedComments($post, 15, Sort::LATEST, filter: 'own');
```

## Replies

```php
$replies = $queries::commentReplies(
    message: $comment,
    relatedModel: $post,
    approvalRequired: $post->approvalRequired(),
    limit: 10,
    sortBy: Sort::LATEST,
    filter: '',
);
```

Pagination is controlled by `commenter.reply.pagination.enabled` / `commenter.reply.pagination.per_page` rather than the commentable model. Pass `$approvalRequired: true` to hide unapproved replies.

## Reaction queries

```php
$users = $queries::reactedUsers($comment, 'like', 10, authMode: true);

$last = $queries::lastReactedUser($comment, 'like', authMode: true);
```

Both return `UserData` instances built from the reaction owner. `$authMode` tells the query which name column `ownerName()` should read (the configured auth user name column when `true`, the guest's `name` column when `false`).

## Counts and users

```php
$queries::guestCommentCount($post);
$queries::userCommentCount($user, $post);
$queries::userReplyCountForMessage($comment, guestMode: true, user: null);
$queries::usersCount();

// Users or guests whose name starts with a prefix (useful for mention suggestions).
$mentions = $queries::usersStartWithName('Ja', guestMode: false, limit: 10);

// Resolve the current guest's name/email data.
$guest = $queries::guest();
```

`usersCount()` counts the configured `commenter.user_model` records. `guest()` returns cached `UserData` when available, otherwise looks up the guest for the current request IP and caches it in `AbstractQueries::$guest`.

## Building custom queries

The concrete `LakM\Commenter\Queries` class exposes two additional helpers that `AbstractQueries` does not declare:

- `Queries::applyFilters($query, $relatedModel, $sortBy, $filter)` — applies the same pipeline used by `allRelatedComments()`: ownership filter, owner reactions eager-load, commenter eager-load, reaction counts, reply counts, approval filtering, score selection for the modern theme, and sorting.
- `Queries::addCount()` — returns the `withCount` definitions for every configured reaction type (for example `likes_count`, `dislikes_count`).

```php
use LakM\Commenter\Enums\Sort;
use LakM\Commenter\ModelResolver;
use LakM\Commenter\Queries;

$query = ModelResolver::commentQuery()->isPinned();

$comments = Queries::applyFilters(
    query: $query,
    relatedModel: $post,
    sortBy: Sort::LATEST,
    filter: '',
)->get();
```

## API Reference

### `LakM\Commenter\Abstracts\AbstractQueries`

Base query service contract bound to `Queries` in the container. Bind your own implementation to customize query behavior.

- **Kind:** abstract class
- **Source:** `src/Abstracts/AbstractQueries.php`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `static $guest` | `?LakM\Commenter\Data\UserData` | `null` | Cached guest data resolved for the current request. |

#### `LakM\Commenter\Abstracts\AbstractQueries::guestCommentCount()`

```php
public abstract static function guestCommentCount(
    Illuminate\Database\Eloquent\Model $relatedModel,
): int
```

Count comments created by the current guest for a commentable model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Illuminate\Database\Eloquent\Model` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Abstracts\AbstractQueries::userCommentCount()`

```php
public abstract static function userCommentCount(
    Illuminate\Contracts\Auth\Authenticatable $user,
    Illuminate\Database\Eloquent\Model $relatedModel,
): int
```

Count comments created by the given user for a commentable model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `Authenticatable&CommenterContract` | — | — |
| `$relatedModel` | `Model&CommentableContract` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Abstracts\AbstractQueries::relatedComment()`

```php
public abstract static function relatedComment(
    Illuminate\Database\Eloquent\Model $relatedModel,
    mixed $commentId,
    ?int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Database\Eloquent\Collection
```

Fetch a specific comment for a commentable model with filters applied.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$commentId` | `mixed` | — | — |
| `$limit` | `?int` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `Collection`

#### `LakM\Commenter\Abstracts\AbstractQueries::allRelatedComments()`

```php
public abstract static function allRelatedComments(
    Illuminate\Database\Eloquent\Model $relatedModel,
    ?int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Pagination\LengthAwarePaginator|Illuminate\Database\Eloquent\Collection
```

Fetch comments for a commentable model with filtering, sorting, and optional pagination.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$limit` | `?int` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `LengthAwarePaginator|Collection`

#### `LakM\Commenter\Abstracts\AbstractQueries::pinnedMsg()`

```php
public abstract static function pinnedMsg(
    Illuminate\Database\Eloquent\Model $relatedModel,
): ?LakM\Commenter\Models\Message
```

Get the currently pinned comment or reply for a commentable model, if one exists.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Illuminate\Database\Eloquent\Model` | — | — |

**Returns:** `?LakM\Commenter\Models\Message`

#### `LakM\Commenter\Abstracts\AbstractQueries::addCount()`

```php
public abstract static function addCount(): array
```

Build reaction count aggregate columns for each configured reaction type.

**Returns:** `array`

#### `LakM\Commenter\Abstracts\AbstractQueries::reactedUsers()`

```php
public abstract static function reactedUsers(
    LakM\Commenter\Models\Message $message,
    string $reactionType,
    int $limit,
    bool $authMode,
): Illuminate\Support\Collection
```

Get the users who reacted to a message with a specific reaction type.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `Message` | — | — |
| `$reactionType` | `string` | — | — |
| `$limit` | `int` | — | — |
| `$authMode` | `bool` | — | — |

**Returns:** `\Illuminate\Support\Collection<int, UserData>`

#### `LakM\Commenter\Abstracts\AbstractQueries::lastReactedUser()`

```php
public abstract static function lastReactedUser(
    LakM\Commenter\Models\Message $message,
    string $reactionType,
    bool $authMode,
): ?LakM\Commenter\Data\UserData
```

Get the most recent user who reacted to a message with a specific reaction type.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `LakM\Commenter\Models\Message` | — | — |
| `$reactionType` | `string` | — | — |
| `$authMode` | `bool` | — | — |

**Returns:** `?LakM\Commenter\Data\UserData`

#### `LakM\Commenter\Abstracts\AbstractQueries::userReplyCountForMessage()`

```php
public abstract static function userReplyCountForMessage(
    LakM\Commenter\Models\Message $message,
    bool $guestMode,
    ?Illuminate\Contracts\Auth\Authenticatable $user,
): int
```

Count replies created by the current user or guest for a message.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `LakM\Commenter\Models\Message` | — | — |
| `$guestMode` | `bool` | — | — |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Abstracts\AbstractQueries::commentReplies()`

```php
public abstract static function commentReplies(
    LakM\Commenter\Models\Message $message,
    Illuminate\Database\Eloquent\Model $relatedModel,
    bool $approvalRequired,
    int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Pagination\LengthAwarePaginator|Illuminate\Database\Eloquent\Collection
```

Fetch replies for a comment with filtering, sorting, reaction counts, and optional pagination.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `Message` | — | — |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$approvalRequired` | `bool` | — | — |
| `$limit` | `int` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `LengthAwarePaginator|Collection`

#### `LakM\Commenter\Abstracts\AbstractQueries::usersStartWithName()`

```php
public abstract static function usersStartWithName(
    string $name,
    bool $guestMode,
    int $limit,
): Illuminate\Support\Collection
```

Find users or guests whose name starts with the given prefix.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$name` | `string` | — | — |
| `$guestMode` | `bool` | — | — |
| `$limit` | `int` | — | — |

**Returns:** `Illuminate\Support\Collection`

#### `LakM\Commenter\Abstracts\AbstractQueries::usersCount()`

```php
public abstract static function usersCount(): int
```

Count all configured commenter user models.

**Returns:** `int`

#### `LakM\Commenter\Abstracts\AbstractQueries::guest()`

```php
public abstract static function guest(): LakM\Commenter\Data\UserData
```

Resolve the current guest's name and email from cached guest data, the secure guest session, or the request IP.

**Returns:** `LakM\Commenter\Data\UserData`

### `LakM\Commenter\Queries`

Default query service backed by the configured Eloquent models.

- **Kind:** class
- **Source:** `src/Queries.php`
- **Extends:** `LakM\Commenter\Abstracts\AbstractQueries`

#### `LakM\Commenter\Queries::guestCommentCount()`

```php
public static function guestCommentCount(Illuminate\Database\Eloquent\Model $relatedModel): int
```

Count comments created by the current guest for a commentable model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Illuminate\Database\Eloquent\Model` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Queries::userCommentCount()`

```php
public static function userCommentCount(
    Illuminate\Contracts\Auth\Authenticatable $user,
    Illuminate\Database\Eloquent\Model $relatedModel,
): int
```

Count comments created by the given user for a commentable model.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$user` | `Authenticatable&CommenterContract` | — | — |
| `$relatedModel` | `Model&CommentableContract` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Queries::applyFilters()`

```php
public static function applyFilters(
    LakM\Commenter\Builders\MessageBuilder $query,
    Illuminate\Database\Eloquent\Model $relatedModel,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter,
): LakM\Commenter\Builders\MessageBuilder
```

Apply ownership filters, reactions, counts, approval checks, scoring, sorting, and search to a message query.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$query` | `MessageBuilder` | — | — |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | — | — |

**Returns:** `MessageBuilder<Comment>`

#### `LakM\Commenter\Queries::allRelatedComments()`

```php
public static function allRelatedComments(
    Illuminate\Database\Eloquent\Model $relatedModel,
    ?int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Pagination\LengthAwarePaginator|Illuminate\Database\Eloquent\Collection
```

Fetch comments for a commentable model with filtering, sorting, and optional pagination.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$limit` | `int|null` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `LengthAwarePaginator|Collection`

#### `LakM\Commenter\Queries::relatedComment()`

```php
public static function relatedComment(
    Illuminate\Database\Eloquent\Model $relatedModel,
    mixed $commentId,
    ?int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Database\Eloquent\Collection
```

Fetch a specific comment for a commentable model with filters applied.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$commentId` | `mixed` | — | — |
| `$limit` | `int|null` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `Collection`

#### `LakM\Commenter\Queries::pinnedMsg()`

```php
public static function pinnedMsg(
    Illuminate\Database\Eloquent\Model $relatedModel,
): ?LakM\Commenter\Models\Message
```

Get the currently pinned comment or reply for a commentable model, if one exists.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$relatedModel` | `Model&CommentableContract` | — | — |

**Returns:** `Message|null`

#### `LakM\Commenter\Queries::addCount()`

```php
public static function addCount(): array
```

Build reaction count aggregate columns for each configured reaction type.

**Returns:** `array`

#### `LakM\Commenter\Queries::reactedUsers()`

```php
public static function reactedUsers(
    LakM\Commenter\Models\Message $message,
    string $reactionType,
    int $limit,
    bool $authMode,
): Illuminate\Support\Collection
```

Get the users who reacted to a message with a specific reaction type.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `Message` | — | — |
| `$reactionType` | `string` | — | — |
| `$limit` | `int` | — | — |
| `$authMode` | `bool` | — | — |

**Returns:** `\Illuminate\Support\Collection<int, UserData>`

#### `LakM\Commenter\Queries::lastReactedUser()`

```php
public static function lastReactedUser(
    LakM\Commenter\Models\Message $message,
    string $reactionType,
    bool $authMode,
): ?LakM\Commenter\Data\UserData
```

Get the most recent user who reacted to a message with a specific reaction type.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `LakM\Commenter\Models\Message` | — | — |
| `$reactionType` | `string` | — | — |
| `$authMode` | `bool` | — | — |

**Returns:** `?LakM\Commenter\Data\UserData`

#### `LakM\Commenter\Queries::userReplyCountForMessage()`

```php
public static function userReplyCountForMessage(
    LakM\Commenter\Models\Message $message,
    bool $guestMode,
    ?Illuminate\Contracts\Auth\Authenticatable $user,
): int
```

Count replies created by the current user or guest for a message.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `LakM\Commenter\Models\Message` | — | — |
| `$guestMode` | `bool` | — | — |
| `$user` | `?Illuminate\Contracts\Auth\Authenticatable` | — | — |

**Returns:** `int`

#### `LakM\Commenter\Queries::commentReplies()`

```php
public static function commentReplies(
    LakM\Commenter\Models\Message $message,
    Illuminate\Database\Eloquent\Model $relatedModel,
    bool $approvalRequired,
    ?int $limit,
    LakM\Commenter\Enums\Sort $sortBy,
    string $filter = '',
): Illuminate\Pagination\LengthAwarePaginator|Illuminate\Database\Eloquent\Collection
```

Fetch replies for a comment with filtering, sorting, reaction counts, and optional pagination.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `Message` | — | — |
| `$relatedModel` | `Model&CommentableContract` | — | — |
| `$approvalRequired` | `bool` | — | — |
| `$limit` | `int|null` | — | — |
| `$sortBy` | `Sort` | — | — |
| `$filter` | `string` | `''` | — |

**Returns:** `LengthAwarePaginator|Collection`

#### `LakM\Commenter\Queries::usersStartWithName()`

```php
public static function usersStartWithName(
    string $name,
    bool $guestMode,
    int $limit,
): Illuminate\Support\Collection
```

Find users or guests whose name starts with the given prefix.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$name` | `string` | — | — |
| `$guestMode` | `bool` | — | — |
| `$limit` | `int` | — | — |

**Returns:** `Illuminate\Support\Collection`

#### `LakM\Commenter\Queries::usersCount()`

```php
public static function usersCount(): int
```

Count all configured commenter user models.

**Returns:** `int`

#### `LakM\Commenter\Queries::guest()`

```php
public static function guest(): LakM\Commenter\Data\UserData
```

Resolve the current guest's name and email from cached guest data, the secure guest session, or the request IP.

**Returns:** `LakM\Commenter\Data\UserData`
