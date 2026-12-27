---
icon: arrow-down-wide-short
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Sorting

### Sorting Comments

Available Options: All the options in [`LakM\Commenter\Enums\Sort`](https://github.com/Lakshan-Madushanka/laravel-comments/blob/main/src/Enums/Sort.php) class.

* `Sort::TOP` - Sort by custom algorithm (default).
* `Sort::LATEST` - Sort by latest comments.
* `Sort::OLDEST` - Sort by oldest comments.
* `Sort::REPLIES` - Sort by replies count

#### Overwrite default sort order

#### **Globally**

Change the `default_sort` option in `commenter.config` file.

```
// commenter.config

use LakM\Commenter\Enums\Sort;

return [
    // Default comments sort order, See Sort::class for available values
    'default_sort' => Sort::TOP,
];
```

#### **Model-wise (Higher priority)**

Define variable `$commmentsSortOrder` and set the value in [`commentable`](../basics/usage.md#commentable-model) model.

```
use Illuminate\Database\Eloquent\Model;
use LakM\Commenter\Concerns\Commentable;
use LakM\Commenter\Contracts\CommentableContract;
use LakM\Commenter\Enums\Sort;

class Post extends Model implements CommentableContract
{
    use Commentable;

    $commmentsSortOrder = Sort::TOP;
}
```

### Sorting Replies

Available Options: Following options in [`LakM\Commenter\Enums\Sort`](https://github.com/Lakshan-Madushanka/laravel-comments/blob/main/src/Enums/Sort.php) class.

* `Sort::LATEST` - Sort by latest comments.
* `Sort::OLDEST` - Sort by oldest comments.

#### Overwrite default sort order

#### Globally

Change the `reply.default_sort` option in `comments.config` file.

```
// commenter.config

use LakM\Commenter\Enums\Sort;

return [
    'reply' => [
        // Default comments sort order, available values: Sort::LATEST, Sort::OLDEST
        'default_sort' => Sort::LATEST,
    ],
];
```

#### **Model-wise (Higher priority)**

Define variable `$repliesSortOrder` and set the value in [`commentable`](../basics/usage.md#commentable-model) model.

```
use Illuminate\Database\Eloquent\Model;
use LakM\Commenter\Concerns\Commentable;
use LakM\Commenter\Contracts\CommentableContract;
use LakM\Commenter\Enums\Sort;

class Post extends Model implements CommentableContract
{
    use Commentable;

    $repliesSortOrder = Sort::TOP;
}
```
