# SimpleURL
### Fast URL access

***

**Instance (url: string|null)**

`var url = new SimpleURL("https://try.com?randomParam=test")`

***

**get (params: array|string)**

Get specific params from url.

`url.get(["randomParam"]) //return ['test']`

`url.get("randomParam") //return 'test'`

***

**add (params: object)**

Add params to url.

`url.add({"anotherParam": "test"}) //return 'https://try.com?randomParam=test&anotherParam=test'`

***

**remove (params: array|string)**

Remove params from url.

`url.remove("anotherParam") //return 'https://try.com?randomParam=test'`

`url.remove(["randomParam"]) //return 'https://try.com/'`

***

**build (params: object)**

Create a new url with specific params.

`url.build({"testParam": "test"}) //return 'https://try.com?testParam=test'`

***

**clean**

Remove all params from url.

`url.clean() //return 'https://try.com/'`