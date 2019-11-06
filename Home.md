Welcome to the gd-ui-react-project wiki!

**Responsive layout**
* Layout is created via graceful degradation strategy
  Breakpoints: 
* 768px for vertical iPad
* 320px for vertical iPhone SE

**Main layout style:**
*  `max-width: 1270px;`
*  `padding: 0 50px;`
*  `padding: 0 30px;` for iPhone 5/SE
*  `box-sizing: border-box;`

**Backend endpoints:**
1. GET /api/items – all items
2. GET /api/items/pagination?page=&size= – items with pagination (1 page – array of items with given size(4 by default))
3. GET /api/Items/:id – item by id
4. POST /api/newsletter – sign up for newsletter
5. GET /api/slider/:id - get slider image + item 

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
