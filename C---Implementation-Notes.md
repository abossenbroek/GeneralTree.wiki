  * ❗ _This is currently work in progress_
  * ❗ _The c++ representation of the tree cannot be saved to disk and will not be retained when restarting rsessions in RStudio_

# Architecture
The root node should remain a `R6` object. Instead of using a single object to represent every node on the tree, the data will be stored at the root level with hash tables. This way a considerable amount of time can be saved because memory access will be more straight forward.

## Data
The root node will require the following hash tables:

 * `internal_node_id` to `left_child`
 * `internal_node_id` to `siblings`
 * `internal_node_id` to `id`
 * `internal_node_id` to `data`

by keeping a list of unique internal numbers we can keep the memory overhead to a minimum.

## Internal representation and Saving to disk
We start first with creating an object that cannot be saved to disk. This object is a C++ pointer in R. This will permit to develop faster since we are not required to write `<>as()` and `wrap()` functions for each implementation. Once we settle on a final implementation we will write a function that permits to serialize the C++ object to a R object.

 - [x] Rewrite first try at C++ implementation [`9f6a62e`](https://github.com/abossenbroek/GeneralTree/commit/9f6a62ebfeef11c1bbbcf78bf6c38de14af48ef6) to `XPtr` see the [Rcpp post on this](http://romainfrancois.blog.free.fr/index.php?post/2010/01/08/External-pointers-with-Rcpp) **done in:** [`57e3b`](https://github.com/abossenbroek/GeneralTree/commit/57e3b7b343c60bab7888a03ef18cacdc3805323b)
 - [ ] ❕ write a function that serializes the C++ object to a R object.

## Testing

 - [x] ❗ Write tests in Catch to test the functionality build into [`9f6a62`](https://github.com/abossenbroek/GeneralTree/commit/9f6a62ebfeef11c1bbbcf78bf6c38de14af48ef6) **done in:** [`03c709c`](https://github.com/abossenbroek/GeneralTree/commit/03c709c182803fade10e683b0b5cba197b767030)

## Challenges
One of the key challenges to port the current implementation to C++ is that C++ requires to know the type of each value before storing it. For this reason we first seek to implement a tree where the key is an string.

 - [x] decide whether to use `boost::variant` or `boost::any` to store data types [`b3a060c`](https://github.com/abossenbroek/GeneralTree/commit/b3a060ced372b13b13018ed3d2e8cd31c412fbca)

The implementation of GeneralTreeInternals maps the key value to an internal
unique node id. To increase speed this mapping is implemented in a `boost::bimap`. The problem that arises from this is that the standard `SEXP` is not hashable and therefore cannot be searched in a `bimap`. We resolve this by creating a `boost::variant` for the key which is hashable. This was implemented and tested in 
[`b3a060c`](https://github.com/abossenbroek/GeneralTree/commit/b3a060ced372b13b13018ed3d2e8cd31c412fbca). 


### Considerations

#### Integer key
The problem with integer keys is that when an integer is converted from R to C++ it becomes a floating point number with a mantissa of 53. This could become a problem on the long term. For now we will settle with a string key for testing.

 - [ ] ❕  test whether string key handles UTF-8 characters correctly.

## Advanced key value
The difficulty for more advanced key value storage is that a compare function is required. We could implement compare functions for various native types and permit more exotic types with a user provided compare function.

# Tasks

 - [ ]  ‼️  add check that inserted key contains only a single value
 - [ ]  ❗ move key to boost::variant
 - [ ]  ❗ write print function
 - [ ]  ❗ write function that returns all the key values in a depth first fashion
 - [x] write R interface to get child keys. [`d4c18fe`](https://github.com/abossenbroek/GeneralTree/commit/d4c18feddcd1308ad7359795ef9a2223cf82c853)
 - [ ] write R interface to get child values.
 - [ ] write R interface to get sibling keys.
 - [ ] write R interface to get sibling values.
 - [ ] write R interface to find node and return a node on which can be added
 - [ ] write tree depth function
 - [ ] write delete function
 - [x] write test to verify whether nodes can be added under each other. Done in [`6027aa4`](https://github.com/abossenbroek/GeneralTree/commit/6027aa481ec48b8b36ed32f5f6cb0424f36c7373)
 - [x] improve function to ensure that a node has siblings. [`3c347d1`](https://github.com/abossenbroek/GeneralTree/commit/3c347d1b3bd847c20632469958ea2a0ba7f2c6d5)
 - [x] write test that verify whether adding multiple siblings work. [`9c1f26e2`](https://github.com/abossenbroek/GeneralTree/commit/9c1f26e2865c794051f98e1067df6e58216261a0)
 - [x] write R interface to addNode [`b53fdab4`](https://github.com/abossenbroek/GeneralTree/commit/b53fdab430f0111915922e703ba301b81a53016f)
 - [x] get child nodes function [`85d776a`](https://github.com/abossenbroek/GeneralTree/commit/85d776a8fea4f09c75d402e4049ef842ad74266d)
 - [x] refactor `find_child` to `get_lchild` to make a clear distinction between `get_childeren` and `get_child`.[`d2433f4`](https://github.com/abossenbroek/GeneralTree/commit/d2433f48b7e74afc5fc4548c6704df440a27e173)
 - [x] write R interface to find node and return value [`b53fdab4`](https://github.com/abossenbroek/GeneralTree/commit/b53fdab430f0111915922e703ba301b81a53016f)
 - [x] write function that returns all the child keys [`24afa83`](https://github.com/abossenbroek/GeneralTree/commit/24afa83f8b5d3f45f0e253a450b9d2e00464e9db)
 - [x] write function that returns all the sibling keys [`24afa83`](https://github.com/abossenbroek/GeneralTree/commit/24afa83f8b5d3f45f0e253a450b9d2e00464e9db)
 - [x] write function that returns all the child values [`735492f`](https://github.com/abossenbroek/GeneralTree/commit/735492ff84a9d1496708d600f97b9d156ae3bd78)
 - [x] write function that returns all the sibling values [`735492f`](https://github.com/abossenbroek/GeneralTree/commit/735492ff84a9d1496708d600f97b9d156ae3bd78)

 - [x] refactor code to have a unique `typedef` for node key [`735492f`](https://github.com/abossenbroek/GeneralTree/commit/735492ff84a9d1496708d600f97b9d156ae3bd78)
 - [x] decide whether to move away from `boost::shared_ptr` to `std::shared_ptr` part of C++11. This would require moving to C++11.[`735492f`](https://github.com/abossenbroek/GeneralTree/commit/735492ff84a9d1496708d600f97b9d156ae3bd78)
 - [x] refactor methods [`1c3737`](https://github.com/abossenbroek/GeneralTree/commit/1c3737dc1281a3f9a7446fd5c38d4d0146ff81ca)
