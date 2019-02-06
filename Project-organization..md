# Overall
This project utilize Rust procedural macro to define all attributes and implement necessary functionalities for each object that delegate their work to Caffe2 C API. The project structure is all object group will have it own crate. For example, Tensor have tensor crate, Storage have storage crate. Each crate will have sub-crate that defines procedural macro attribute which each object it it own group need to have. For example: Tensor group will have FloatTensor, ByteTensor, IntTensor. Each of these object implement Tensor trait that define all necessary Tensor create/modify functionalities.

## Root
Project root contain frontend for ease of use. It have one sub-crate to handle shape! macro.
The project also leverage build script inside `build.rs` to generate populate_macro! for every tensor.
### shape_derive
A procedural macro crate that implement shape! macro.
### build.rs
It has one private function `implement_tensor_construction` that handle generate all public `populate_tensor!` macro and all private function that these macro depend on.

## storage crate.
This crate contains TensorStorage trait, some unit structs, and some test cases. These unit structs got it functionalities from sub-crate storage-derive.
### storage-derive crate
This sub-crate contain procedural macro attribute that add all necessary attributes to unit struct. It also implement TensorStorage trait defined in parent crate.

## tensor crate
This crate contains Tensor trait, some unit structs, and some test cases. These unit structs got its functionalities from sub-crate tensor-derive.
This crate also make use build script inside `build.rs` to implement tensor type conversion.
### tensor-derive sub-crate
This sub-crate contain procedural macro attribute that add all necessary attributes to unit struct. It also implement Tensor trait defined in parent crate.
### build.rs
Implement type conversion between all supported tensor type.