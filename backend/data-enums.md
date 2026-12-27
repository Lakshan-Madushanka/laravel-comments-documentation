---
description: "Data transfer objects and enums used by backend APIs."
---

# Data & Enums

These data transfer objects carry input between your application and Commenter's actions, views, and Livewire components. All three are `final` classes that implement Livewire's `Wireable` and can be serialized through Livewire's request lifecycle. `MessageData` and `GuestData` also implement Laravel's `Arrayable`.

## MessageData

Carries a message body plus optional guest identity fields.

```php
use LakM\Commenter\Data\MessageData;

// Auth mode: only text is needed.
$data = new MessageData(text: 'Great article!');

// Guest mode: add the guest's display name and email.
$guestMessage = new MessageData(
    text: 'Great article!',
    name: 'Jane Doe',
    email: 'jane@example.com',
);
```

- `text` — message body (required).
- `name`, `email` — optional guest identity fields.
- `ip_address` — defaults to `request()->ip()` when omitted.
- `fromArray($data)` — builds from an array; `name` and `email` fall back to `''`, and `ip_address` is always the current request IP.
- `toArray()` — returns `text`, `name`, `email`, and `ip_address`.
- `toLivewire()` / `fromLivewire()` — Livewire serialization hooks.

## GuestData

Carries guest identity and IP address for guest-mode actions.

```php
use LakM\Commenter\Data\GuestData;

$guestData = new GuestData(
    name: 'Jane Doe',
    email: 'jane@example.com',
);
```

- `name`, `email`, `ip_address` — all optional; `ip_address` defaults to `request()->ip()`.
- `fromArray($data)` — `name` and `email` fall back to `''`; `ip_address` is the current request IP.
- `toArray()` — returns `name`, `email`, and `ip_address`.
- `toLivewire()` / `fromLivewire()` — Livewire serialization hooks.

## UserData

Read-only projection of a commenter returned by query helpers and mention search.

```php
use LakM\Commenter\Data\UserData;

$user = new UserData(name: 'Jane Doe', email: 'jane@example.com', photo: 'https://example.com/avatar.jpg');
```

- `name` — display name (required parameter, may be `null`).
- `email`, `photo` — optional email and photo URL.
- `toLivewire()` / `fromLivewire()` — Livewire serialization hooks.

`Queries::reactedUsers()`, `Queries::lastReactedUser()`, `Queries::usersStartWithName()`, and `Queries::guest()` return `UserData` instances.

## Sort enum

`LakM\Commenter\Enums\Sort` is a string-backed enum accepted by query methods and sort configuration.

```php
use LakM\Commenter\Enums\Sort;

$defaultSort = Sort::TOP;      // 'top' — highest computed score
$newestFirst = Sort::LATEST;   // 'latest'
$oldestFirst = Sort::OLDEST;   // 'oldest'
$mostReplies = Sort::REPLIES;  // 'replies'

$post->getCommentsSortOrder(); // returns a Sort case
```

| Case | Value | Behavior |
| --- | --- | --- |
| `TOP` | `top` | Orders by computed `score` descending. |
| `LATEST` | `latest` | Orders newest first. |
| `OLDEST` | `oldest` | Orders oldest first. |
| `REPLIES` | `replies` | Orders by reply count descending. |

Use `Sort` cases wherever config expects a sort order (`commenter.default_sort`, `commenter.reply.default_sort`) or when passing `$sortBy` to `Queries` methods.

## API Reference

### `LakM\Commenter\Data\GuestData`

Data transfer object containing guest identity data used when creating comments or replies in guest mode.

- **Kind:** final class
- **Source:** `src/Data/GuestData.php`
- **Implements:** `Illuminate\Contracts\Support\Arrayable`, `Livewire\Wireable`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$email` | `?string` | `null` | Guest email address. |
| `$ip_address` | `?string` | `null` | Guest IP address; defaults to the current request IP. |
| `$name` | `?string` | `null` | Guest display name. |

#### `LakM\Commenter\Data\GuestData::fromArray()`

```php
public static function fromArray(array $data): self
```

Create guest data from an array, defaulting the IP address to the current request IP.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$data` | `array` | — | — |

**Returns:** `self`

#### `LakM\Commenter\Data\GuestData::toArray()`

```php
public function toArray(): array
```

Convert the guest data to an array.

**Returns:** `array`

#### `LakM\Commenter\Data\GuestData::toLivewire()`

```php
public function toLivewire(): array
```

Serialize the guest data for Livewire.

**Returns:** `array`

#### `LakM\Commenter\Data\GuestData::fromLivewire()`

```php
public static function fromLivewire($value): static
```

Restore guest data from Livewire state.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$value` | — | — | — |

**Returns:** `static`

### `LakM\Commenter\Data\MessageData`

Data transfer object containing message text and optional commenter identity fields.

- **Kind:** final class
- **Source:** `src/Data/MessageData.php`
- **Implements:** `Illuminate\Contracts\Support\Arrayable`, `Livewire\Wireable`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$email` | `?string` | `null` | Optional guest email address. |
| `$ip_address` | `?string` | `null` | Guest IP address; defaults to the current request IP. |
| `$name` | `?string` | `null` | Optional guest display name. |
| `$text` | `string` | — | The message body. |

#### `LakM\Commenter\Data\MessageData::fromArray()`

```php
public static function fromArray(array $data): self
```

Create message data from an array of fields.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$data` | `array` | — | — |

**Returns:** `self`

#### `LakM\Commenter\Data\MessageData::toArray()`

```php
public function toArray(): array
```

Convert the message data to an array.

**Returns:** `array`

#### `LakM\Commenter\Data\MessageData::toLivewire()`

```php
public function toLivewire(): array
```

Serialize the message data for Livewire.

**Returns:** `array`

#### `LakM\Commenter\Data\MessageData::fromLivewire()`

```php
public static function fromLivewire($value): static
```

Restore message data from Livewire state.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$value` | — | — | — |

**Returns:** `static`

### `LakM\Commenter\Data\UserData`

Data transfer object containing a commenter's name, email, and profile photo URL.

- **Kind:** final class
- **Source:** `src/Data/UserData.php`
- **Implements:** `Livewire\Wireable`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$email` | `?string` | `null` | Commenter email address. |
| `$name` | `?string` | — | Commenter display name. |
| `$photo` | `?string` | `null` | Commenter photo URL. |

#### `LakM\Commenter\Data\UserData::toLivewire()`

```php
public function toLivewire(): array
```

Serialize the user data for Livewire.

**Returns:** `array`

#### `LakM\Commenter\Data\UserData::fromLivewire()`

```php
public static function fromLivewire($value): static
```

Restore user data from Livewire state.

**Parameters**

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `$value` | — | — | — |

**Returns:** `static`

### `LakM\Commenter\Enums\Sort`

Sorting options supported by comment and reply queries.

- **Kind:** backed enum
- **Source:** `src/Enums/Sort.php`
- **Implements:** `BackedEnum`, `UnitEnum`

#### Cases

| Case | Value | Description |
| --- | --- | --- |
| `TOP` | `'top'` | Order by computed score, highest first. |
| `LATEST` | `'latest'` | Order by newest first. |
| `OLDEST` | `'oldest'` | Order by oldest first. |
| `REPLIES` | `'replies'` | Order by reply count, highest first. |
