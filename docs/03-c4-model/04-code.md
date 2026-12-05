# C4 Level 4: Code view, data shapes

Not applicable: the site has no classes, no ORM models and no database schema. The only data
with a defined shape is the product catalogue (plain objects in `js/data/products.js`) and the
two stored lists kept by the bag module. This page shows those shapes only. It does not list
the product records or their values.

```mermaid
classDiagram
    class Product {
        +string id
        +string name
        +string sku
        +string ref
        +string sfx
        +boolean featured
        +boolean onSale
        +number price
        +number salePrice
    }
    class BagLine {
        +string id
        +string size
        +int qty
    }
    class WishlistEntry {
        +string id
    }
    class Size {
        <<enumeration>>
        XS
        S
        M
        L
        XL
        XXL
    }
    BagLine "1" --> "1" Product : refers to by id
    WishlistEntry "1" --> "1" Product : refers to by id
    BagLine "1" --> "1" Size : has one
```

## Shape notes

| Shape | Where it lives | Rules enforced in code |
|-------|----------------|------------------------|
| Product | `js/data/products.js`, array `PRODUCTS` | Found by `id` (`byId`). The price paid is `salePrice` when `onSale` is set (`priceOf`). Image filenames are hand-authored and case-exact. Prices are formatted with `fmt` (`A$`, two decimals). |
| BagLine | `zenji.v1.bag` in `localStorage`, held in `js/core/bag.js` | Entries need a string `id`, a size from the list, and a positive integer `qty`. The quantity is capped at 99. |
| WishlistEntry | `zenji.v1.wish` in `localStorage`, held in `js/core/bag.js` | Entries must be strings, and an `id` must match a product when it is shown. |
| Size | `SIZES` in `js/data/products.js` | Six values from XS to XXL. `addToBag` refuses any other value. |

The fields above are the ones the code reads. Some products carry extra display fields (for
example the Japanese sound-effect mark and the back-image references). They are documented in
the catalogue file header, not here.

**Evidence:** `js/data/products.js`, `js/core/bag.js`, `js/core/store.js`
