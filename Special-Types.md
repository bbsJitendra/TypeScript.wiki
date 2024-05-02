TypeScript has special types that may not refer to any specific type of data.
* `Type: any`
* `Type: unknown`
* `Type: never`
* `Type: undefined & null`

`let y: undefined = undefined;`
`console.log(typeof y);//undefined`

`let z: null = null;`
`console.log(typeof z);//object`

`console.log(y==z);//true`

Q:Create an empty "myVar" variable, and disable type checking= `any`

