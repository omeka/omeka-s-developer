# Hierarchy

## REST API endpoints

- `/api/hierarchy`
- `/api/hierarchy/:id`
- `/api/hierarchy_grouping`
- `/api/hierarchy_grouping/:id`

A **hierarchy** is a named tree. Its nodes are **groupings**, which are stored as a flat list: each grouping belongs to one hierarchy, optionally points to an item set, and points to its parent by grouping ID. Top-level groupings have a parent of `0`.

Anyone can search and read hierarchies and groupings. Only global and site administrators can create, update, and delete them.

### Querying

Hierarchies can be filtered by:

- `label`: exact label

Groupings can be filtered by:

- `hierarchy`: hierarchy ID
- `parent_grouping`: parent grouping ID (`0` for top-level groupings)
- `item_set`: item set ID
- `label`: exact label
- `position`: exact position

Both can be sorted with `sort_by` set to `id`, `label`, or `position`. To get every grouping in a hierarchy in display order:

```
GET /api/hierarchy_grouping?hierarchy=4&sort_by=position
```

A grouping is returned with its hierarchy embedded and a reference to its item set:

```json
{
    "@context": "http://example.com/api-context",
    "@id": "http://example.com/api/hierarchy_grouping/687",
    "@type": "o-module-hierarchy:HierarchyGrouping",
    "o:id": 687,
    "o-module-hierarchy:parent_grouping": 686,
    "o-module-hierarchy:label": "",
    "o:item_set": {
        "@id": "http://example.com/api/item_sets/73443",
        "o:id": 73443
    },
    "o-module-hierarchy:hierarchy": {
        "@id": "http://example.com/api/hierarchy/64",
        "@type": "o-module-hierarchy:Hierarchy",
        "o:id": 64,
        "o-module-hierarchy:label": "Collections",
        "o-module-hierarchy:position": 1
    },
    "o-module-hierarchy:position": 3
}
```

An empty label means the grouping displays the title of its item set. `o:item_set` is `null` when the grouping has no item set, and also when the item set is private and the current user cannot view it.

### Creating and updating

Write requests accept the same keys that reads return. To create a hierarchy:

```json
POST /api/hierarchy

{
    "o-module-hierarchy:label": "Collections"
}
```

Then create its groupings, parents first, since a child needs its parent's ID:

```json
POST /api/hierarchy_grouping

{
    "o-module-hierarchy:hierarchy": {"o:id": 4},
    "o-module-hierarchy:parent_grouping": 0,
    "o:item_set": {"o:id": 73443},
    "o-module-hierarchy:label": "",
    "o-module-hierarchy:position": 1
}
```

The hierarchy and item set can be given either as a reference, as above, or as a plain ID. Unprefixed keys (`label`, `position`, `hierarchy`, `parent_grouping`, `item_set`) are also accepted; if a request sends both forms of a key, the prefixed one is used. This means a grouping returned by a `GET` can be edited and sent back as is.

`hierarchy` is required; a grouping without one fails validation with "A grouping must belong to a hierarchy." A hierarchy or item set ID that does not exist returns a not found error. `item_set` and `label` are optional, but a grouping should have at least one of them or it will display as "[Untitled]". A missing, `null`, or empty `parent_grouping` is stored as `0`, making the grouping top-level.

Use `PATCH` rather than `PUT` to change individual fields. A `PUT` replaces every field it can: omitting `parent_grouping` moves the grouping to the top level, omitting `item_set` or `label` clears it, and omitting `position` resets it (see below). Omitting `hierarchy` keeps the grouping in its current hierarchy.

```json
PATCH /api/hierarchy_grouping/687

{
    "o-module-hierarchy:label": "Manuscripts"
}
```

### Ordering

Hierarchies and groupings are displayed sorted by `position`. Siblings with the same position fall back to database order (usually the order they were created). A position only needs to order a grouping among its siblings; it does not need to be unique or contiguous.

To control the order over REST, send `position` with each request. It is stored as given. If a request does not send a numeric position, the module assigns one itself, counting up from 1 in the order resources are saved during a single request. Since every REST request saves one resource, each one gets position 1. The admin interface relies on this counter, saving a whole hierarchy in one request.

### Deleting

Deleting a hierarchy deletes all of its groupings. Deleting a grouping also deletes all of its descendants.

## Displaying hierarchies on a site

A hierarchy appears on a site only after it is assigned to that site. Assignments are stored in the `site_hierarchies` site setting as a list of hierarchy IDs:

```php-inline
$siteSettings->set('site_hierarchies', [
    ['id' => 4],
    ['id' => 7],
], $siteId);
```

The Hierarchy page block and resource page block only offer hierarchies in this list.

## Using hierarchies from another module

Modules can read hierarchies through the PHP API like any other resource. To demonstrate this let's write a view helper named `myHierarchyTree` that returns a hierarchy as a nested array, which could then be rendered as a menu, exported, or passed to JavaScript. First, register the helper in your module's configuration.

```php-inline
'view_helpers' => [
    'invokables' => [
        'myHierarchyTree' => \MyModule\View\Helper\MyHierarchyTree::class,
    ],
],
```

Then, make the helper itself. Since groupings are stored as a flat list, we fetch every grouping in the hierarchy once, sorted by position, then index them by parent.

```php
<?php
namespace MyModule\View\Helper;

use Hierarchy\Api\Representation\HierarchyGroupingRepresentation;
use Laminas\View\Helper\AbstractHelper;

class MyHierarchyTree extends AbstractHelper
{
    /**
     * Get a hierarchy as a nested array of groupings.
     *
     * @param int $hierarchyId
     * @return array
     */
    public function __invoke($hierarchyId) : array
    {
        $groupings = $this->getView()->api()->search('hierarchy_grouping', [
            'hierarchy' => $hierarchyId,
            'sort_by' => 'position',
        ])->getContent();

        // Index groupings by parent ID. Top-level groupings have a parent of 0.
        $childrenByParent = [];
        foreach ($groupings as $grouping) {
            $childrenByParent[(int) $grouping->getParentGrouping()][] = $grouping;
        }
        return $this->buildTree($childrenByParent, 0);
    }

    /**
     * Recursively build the tree below a parent grouping.
     *
     * @param array $childrenByParent
     * @param int $parentId
     * @return array
     */
    protected function buildTree(array $childrenByParent, int $parentId) : array
    {
        $tree = [];
        foreach ($childrenByParent[$parentId] ?? [] as $grouping) {
            $tree[] = [
                'id' => $grouping->id(),
                'label' => $this->getLabel($grouping),
                'item_set' => $grouping->getItemSet() ? $grouping->getItemSet()->id() : null,
                'children' => $this->buildTree($childrenByParent, $grouping->id()),
            ];
        }
        return $tree;
    }

    /**
     * Get the label of a grouping, falling back to its item set title.
     *
     * @param HierarchyGroupingRepresentation $grouping
     * @return string
     */
    protected function getLabel(HierarchyGroupingRepresentation $grouping) : string
    {
        if ($grouping->getLabel()) {
            return $grouping->getLabel();
        }
        $itemSet = $grouping->getItemSet();
        return $itemSet ? $itemSet->displayTitle() : '[Untitled]'; // @translate
    }
}
```

Note that `getItemSet()` returns `null` both when a grouping has no item set and when its item set is private and the current user cannot view it, so always check it before use.

Use it in any view:

```php-inline
<?php $tree = $this->myHierarchyTree(4); ?>
```

Note that the grouping representation's `getHierarchy()` returns the `Hierarchy\Entity\Hierarchy` entity, not a representation. Use `getHierarchy()->getId()` for its ID, or read it through the API for its representation:

```php-inline
$hierarchy = $this->api()->read('hierarchy', $grouping->getHierarchy()->getId())->getContent();
```

### Creating hierarchies

Writing works the same way through the PHP API, with the same keys as the REST API. Within a single request, groupings created without a `position` are numbered in the order they are created, so creating them in display order gives them the correct order. Pass `position` explicitly to set it yourself. Only administrators are allowed to write, so run this as an administrator, for example from an admin controller or a job started by one.

```php
$api = $services->get('Omeka\ApiManager');

$hierarchy = $api->create('hierarchy', [
    'o-module-hierarchy:label' => 'Collections',
])->getContent();

$parent = $api->create('hierarchy_grouping', [
    'o-module-hierarchy:hierarchy' => $hierarchy->id(),
    'o-module-hierarchy:parent_grouping' => 0,
    'o:item_set' => $parentItemSetId,
])->getContent();

// Children are positioned in the order they are created.
foreach ($childItemSetIds as $childItemSetId) {
    $api->create('hierarchy_grouping', [
        'o-module-hierarchy:hierarchy' => $hierarchy->id(),
        'o-module-hierarchy:parent_grouping' => $parent->id(),
        'o:item_set' => $childItemSetId,
    ]);
}
```
