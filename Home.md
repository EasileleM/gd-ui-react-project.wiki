Welcome to the gd-ui-react-project wiki!

**Adaptive layout**
* Layout is created via graceful degradation strategy
* Breakpoints: 
* 1024px for horizontal iPad
* 768px for vertical iPad
* 320px for vertical iPhone SE

**Main layout style:**
*  `max-width: 1270px;`
*  `padding: 0 50px;`
*  `padding: 0 30px;` for iPhone 5/SE && iPad
*  `box-sizing: border-box;`

**Backend paginaton:**
In such endpoints, which support pagination, you can add query field "size"(4 by default) and "page"(1 by default).

**Backend filters:**
In such endpoints, which support filters, you can add query field "filter=true" and then add special filters with wanted values: 
"brands=value1,value2...", "categories=value3,value4..", "brands=value5,value6..", "colors=value7,value8..", "sizes=value9,value10..", "minprice", "minprice"

**Backend endpoints:**
1. `GET /api/items/:id` – item by id
2. `GET /api/items?id=` – array of items with given id's (e.g. id=1,2,3 will return items with id's 1, 2, 3) and
  array of invalid or not-found id's.
3. `GET /api/items/recent` – array of recently added items (pagination is supported)
4. `GET /api/items/sales` – array of items with highest sales (pagination is supported)
5. `GET /api/items/related/:id` - array of items, related with item with provided id (pagination is supported)
6. `GET /api/items/all - array of items (pagination and filters are supported)
7. `GET /api/filter` - allowed filters
8. `POST /api/newsletter` – sign up for newsletter
9. `GET /api/slider/:id` - slider image + item by id
10. `GET /api/slider` - return all slides (support "amount" query field)

**MongoDB connection:**
1. Install via Homebrew – `brew install mongodb/brew/mongodb-community-shell`
2. Add <your Mongo Shell's download directory>/bin to your $PATH variable
3. mongo "mongodb+srv://react-vptyr.mongodb.net/shop" --username admin

**Item entity structure:**
- name
- bundleInfo
- description
- price
- sizes
- colors
- images
- sale
- rating
- categories
- brand
- creationDate
