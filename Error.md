<a name="module_Error"></a>

## Error
Contains error messages and emitters.


* [Error](#module_Error)
    * [~error(key, ...params)](#module_Error..error)
        * [.fatal(key, ...params)](#module_Error..error.fatal)

<a name="module_Error..error"></a>

### Error~error(key, ...params)
**Kind**: inner method of <code>[Error](#module_Error)</code>  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | Error key |
| ...params | <code>string</code> | Any amount of strings to replace %@'s in the error message |

<a name="module_Error..error.fatal"></a>

#### error.fatal(key, ...params)
**Kind**: static method of <code>[error](#module_Error..error)</code>  
**Access:** public  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>string</code> | Error key |
| ...params | <code>string</code> | Any amount of strings to replace %@'s in the error message |

