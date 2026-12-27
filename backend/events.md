---
description: "Events dispatched during comment and reply lifecycle operations."
---

# Events

Commenter dispatches Laravel events for the comment and reply lifecycle. Listen to them with standard Laravel event listeners or `Event::listen()`.

| Event | Payload | Dispatched by |
| --- | --- | --- |
| `LakM\Commenter\Events\Comment\CommentCreated` | `$model` — the created `Comment` | `Actions\Comment\CreateAction::execute()` |
| `LakM\Commenter\Events\Comment\CommentUpdated` | `$model` — the updated `Comment` | `Actions\Comment\UpdateAction::execute()` when the text changed and the save succeeded |
| `LakM\Commenter\Events\Comment\CommentDeleted` | `$model` — the deleted `Comment` | `Actions\Comment\DeleteAction::execute()` after a successful delete |
| `LakM\Commenter\Events\Reply\ReplyCreated` | `$message` — the parent `Message`, `$reply` — the created `Reply` | `Actions\Reply\CreateAction::execute()` |
| `LakM\Commenter\Events\Reply\ReplyUpdated` | `$model` — the updated `Reply` | `Actions\Reply\UpdateAction::execute()` when the text changed and the save succeeded |
| `LakM\Commenter\Events\Reply\ReplyDeleted` | `$model` — the deleted `Reply` | `Actions\Reply\DeleteAction::execute()` after a successful delete |

> **Note:** The built-in events use Laravel's `Dispatchable`, `InteractsWithSockets`, and `SerializesModels` traits. When you override one of the write actions with a custom `$using` callback, the action skips the default event dispatch — dispatch the event yourself from the callback if listeners need it.

## Listening to events

```php
use Illuminate\Support\Facades\Event;
use LakM\Commenter\Events\Comment\CommentCreated;

Event::listen(CommentCreated::class, function (CommentCreated $event) {
    // $event->model is the new Comment
    $event->model->load('commentable');
});
```

You can also register a listener class in a service provider or let Laravel's event discovery find it:

```php
use LakM\Commenter\Events\Comment\CommentCreated;

class NotifyPostAuthor
{
    public function handle(CommentCreated $event): void
    {
        // ...
    }
}
```

## When events fire

- **Created** events fire after the database write succeeds. Guest-mode replies return the created reply and dispatch `ReplyCreated` outside the transaction.
- **Updated** events fire only when the comment/reply `text` actually changed and `save()` returned truthy. Update actions set `approved` to `false` before saving, so updated messages may need re-approval when approval is required.
- **Deleted** events fire only when `delete()` returned truthy.
- **Pin changes** do not dispatch an event; listen to model events or handle updates in your own code if you need notifications.

## API Reference

### `LakM\Commenter\Events\Comment\CommentCreated`

Dispatched after a comment is created.

- **Kind:** class
- **Source:** `src/Events/Comment/CommentCreated.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `LakM\Commenter\Models\Comment` | — | The comment that was created. |

### `LakM\Commenter\Events\Comment\CommentDeleted`

Dispatched after a comment is deleted.

- **Kind:** class
- **Source:** `src/Events/Comment/CommentDeleted.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `LakM\Commenter\Models\Comment` | — | The comment that was deleted. |

### `LakM\Commenter\Events\Comment\CommentUpdated`

Dispatched after a comment is updated.

- **Kind:** class
- **Source:** `src/Events/Comment/CommentUpdated.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `LakM\Commenter\Models\Comment` | — | The comment that was updated. |

### `LakM\Commenter\Events\Reply\ReplyCreated`

Dispatched after a reply is created.

- **Kind:** class
- **Source:** `src/Events/Reply/ReplyCreated.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$message` | `LakM\Commenter\Models\Message` | — | The comment the reply belongs to. |
| `$reply` | `LakM\Commenter\Models\Reply` | — | The reply that was created. |

### `LakM\Commenter\Events\Reply\ReplyDeleted`

Dispatched after a reply is deleted.

- **Kind:** class
- **Source:** `src/Events/Reply/ReplyDeleted.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `LakM\Commenter\Models\Reply` | — | The reply that was deleted. |

### `LakM\Commenter\Events\Reply\ReplyUpdated`

Dispatched after a reply is updated.

- **Kind:** class
- **Source:** `src/Events/Reply/ReplyUpdated.php`
- **Uses traits:** `Illuminate\Broadcasting\InteractsWithSockets`, `Illuminate\Foundation\Events\Dispatchable`, `Illuminate\Queue\SerializesModels`

#### Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `$model` | `LakM\Commenter\Models\Reply` | — | The reply that was updated. |
