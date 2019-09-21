Refer to this document and follow these standards while coding.
# JavaScript
## No semicolons
Yes, it may sound weird to some, but javascript can be written without semicolons. For maintaining consistency, semicolons should not be used.
## Variable naming
**Do not** use variable names like a, b, or xyz. Use suggestive variable names so that other developers can also understand your code. Also, use snake_casing instead of camelCasing or PascalCasing.

|  Wrong  |  Right |
|---------|---------|
|`var i = 0`|         |
|`var numUsers = 0`|`var num_users = 0`|
|`var NumUsers = 0`|      |

## Exporting modules
For exporting functions, export them as you create them. Avoid using module.exports wherever possible. This eliminates the possibility of forgetting to export a functionality.

|  Wrong  |  Right |
|---------|---------|
|`var login = (req, res) => {`<br>`// something`<br>`}`<br>`var logout = (req, res) => {`<br>`// something`<br>`}`<br>`module.exports = {login, logout}`| `exports.login = (req, res) => {`<br>`// something`<br>`}`<br>`exports.logout = (req, res) => {`<br>`//something`<br>`}`

## Function definitions
Use the shorthand version.

|  Wrong  |  Right |
|---------|---------|
|`var x = function(x, y) {`<br>`return x \* y`<br>`}`|`var x = (x, y) => x \* y`

## Handling HTTP requests
Sending status with HTTP requests is necessary.

|  Wrong  |  Right |
|---------|---------|
|`res.send("OK")`|`res.status(200).send("OK")`|

## HTML
### Guidelines:
* Always keep your code tidy.
* Always declare the document type first
 
|  Wrong  |  Right |
|---------|---------|
|`<!doctype html>`|`<!DOCTYPE html>`|

Note that **DOCTYPE** is written in capital not small, in all HTML documents.
* Use lowercase for elemnts names as well as attributes.

|  Wrong  |  Right |
|---------|---------|
|`<SECTION></SECTION>`|`<section class="hello"></section>`|

**DO NOT** use uppercase for any element names.
* Use closing tags, don't omit them and they must come on a new line.

|  Wrong  |  Right |
|---------|---------|
|`<div. . . .</div>`|`<div>`<br>`...`<br>`</div>`|

**Exception:** If there's only one line of content within a tag, ending tag should be on the same line.
* Nested elements should be tabbed like so:

|  Wrong  |  Right |
|---------|---------|
|`<div id="parent"><div id="child"></div></div>`|`<div id="parent">`<br>`<div id="child">`
     </div>
</div>
