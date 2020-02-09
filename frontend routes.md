## Frontend Routes

Structure:
+ `Root`
  + `App`
    + `NavBar`
      + Logo, Search, NavLinks, SessionLinks
    + main component*
    + `Sidebar` <- extensible by Profile and Products
    + `Footer`

The following routes, will render as the main component*.

 🚪- Logged in users redirected

 🔒- Must be logged in to access
+ `/`
  + `Splash`
+ `/login` 🚪
  + `SessionForm`
+ `/signup` 🚪
  + `SessionForm`
+ `/feed` 
  + `ProductIndex`
    + `ProductIndexItem`
+ `/profile` 🔒
  + similar to users below, but behind auth
+ `/users/:userId`
  + `ProfileComponent`
  + `ProductIndex`
    + `ProductIndexItem`
  + `ProfileSidebar` 
    + goals, upvotes, aggregated data
+ `/products/new` 🔒
  + `ProductForm`
+ `/products/:productId`
  + `ProductComponent`
    + carousel, description, discussion, newCommentForm, review list, 
  + `ProductSidabar`
    + related products list
+ `/products/:productId/edit` 🔒
  + `ProductForm`
+ `/search`
  + similar to feed, but can also have users displayed
  + search results or tags ?query=hello or ?tag=hi