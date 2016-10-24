#Welcome to the KGF_OpenCL wiki!

This library was created as part of an MSc project on OpenCL in Heriot-Watt university. This helper library does enable fast prototyping of OpenCL kernels, and performance tuning. It was fun meddling with the OpenCL API and also to design a library that could provide both of the aforementioned targets.

##Library structure

This library is separated in 2 main sections. The first (KGF_API_OpenCL) is a low level API that actually performs the OpenCL calls and wraps around them to provide a more data-driven structure (using structs to hold most of the api information and functions to populate/utilize the data in those structs). This section provides facilities for loading a kernel from a file at run-time, with the additional performance hit, as well as feeding the kernel code from a string. The first section is targeting low level control over OpenCL with regards to performance tuning.

The second section (KGF_OpenCL_easy) further wraps OpenCL functionality, by providing structs that enclose most of the data required in the first section and functions that group the calls to the functions of the first section. The second section is targeting better ease of use and rapid prototyping rather than performance. It requires the kernels to be loaded from a file at runtime, to ease editing.

###KGF conventions compliance

The library was also intended to be used as a static library for the Katsigiannis General Framework (KGF) and the Katsigiannis General and Game framework (KG2F). To that end it utilizes the naming conventions of those two frameworks:

1. All available structs and functions are prefixed with a shortcut of the name of their utility and an underscore (eg. OCL_ from OpenCL and OCL_easy_ from OpenCL easy).
1. All available structs and functions that will be public and not contain functionality internal to the utility are prefixed with the above prefix, followed by API and an underscore (OCL_API_).
1. All available function that manipulate a struct with the given data should follow one of the above prefix with the struct name, an underscore and the action performed (eg. OCL_API_kernel_init -> initialize a kernel struct).
1. All functions that perform a more complicated action can be as descriptive as required (eg. OCL_create_context -> perform the OpenCL calls to allocate a context and create and attach a command queue to it).