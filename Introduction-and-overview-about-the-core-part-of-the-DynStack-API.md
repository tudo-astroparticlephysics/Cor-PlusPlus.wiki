## Storage Container
The core part of the stack is made up from one or multiple storage container. Those classes handle the actual storage required by the stack and implement all basic functionality.

| Name | Description |
|:---------:|:--------------|
| [LiFo]()  | **Last In-First Out** storage (similar to a normal array) | 
| [FiFo]()  | **First In-First Out** storage     |  
| [Null]()  | Discards all objects written to it | 

## Modifier
The modifier classes are used to extend the the base functionality delivered by a **single** storage container or another stack. Each one implements only basic functionality that can be combined to create more complex functions. 

| Name | template | ctor. |Description | 
|:---------:|:-----|:----|:--------------|
| [filter](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/filter) | <pre lang="cpp"> int (const object* const)</pre> |  | Filter objects depending on the return value of the function. If 0 is returned the element will be passed down another level, otherwise it will be removed and [CORSIKA](https://www.ikp.kit.edu/corsika/) receives the return value |
| [in_callback](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/in_callback) | <pre lang="cpp"> void(const object* const)</pre> |  | Calls the function before element is passed down to the next level|
| [in_modify](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/in_modiy) | <pre lang="cpp"> object(const object* const)</pre> |  | Calls the function and passes the returned value to the next level. This function can be used to store additional data for every particle.|
| [out_callback](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/out_callback) | <pre lang="cpp"> void(const object* const)</pre> |  | Calls the the function after an element is requested from the storage and passes the element one layer up. |
| [out_modify](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/out_modify) | <pre lang="cpp"> void(object*)</pre> |  | Forwards the read request to the layer below and modifies the element before it will be passed a layer up. This should not introduce a copy of the element.|
|[overflow_to_disk](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/overflow_to_disk) | <pre lang="cpp"> unsigned int</pre> |  | When one underlying layer returns a value not equal to zero this module will save the object to a second storage with a size defined by the given integer. If this storage is full its written to the hard disk and received when the storage is empty again. Read operations are forwarded to the underlying layer until it is empty. (**this feature is currently incomplete**) | 
|[sorted](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/sorted) | <pre lang="cpp"> unsigned int, unsigned int(const object* const)</pre> | - |  |
|[timer](https://github.com/tudo-astroparticlephysics/Cor-PlusPlus/wiki/timer) | <pre lang="cpp"> void(std::array<std::chrono::high_resolution_clock::duration, 7>, std::array<unsigned int, 6>)</pre> | - |  |

## Advanced Modifier

| Name | Description |
|:---------:|:--------------|