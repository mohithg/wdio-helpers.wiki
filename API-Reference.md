## API

<dl>
<dt><a href="#load">load(url)</a></dt>
<dd><p>loads the url in the browser.</p>
</dd>
<dt><a href="#wait">wait(selector)</a></dt>
<dd><p>Accepts selector to wait for the element to appear in the DOM and scroll the page to that element in the screen.</p>
</dd>
<dt><a href="#click">click(selector, [index])</a></dt>
<dd><p>clicks the selector specified and if there are multiple elememts with the same selector it will choose based on the index. Note that it waits until selector appears in the DOM.</p>
</dd>
<dt><a href="#setValue">setValue(selector, [index], [value])</a></dt>
<dd><p>Set Value in any selector</p>
</dd>
<dt><a href="#waitForElementToGo">waitForElementToGo(selector, [index])</a></dt>
<dd><p>Waits until element is not visible in DOM. Selector will choose based on the index.</p>
</dd>
<dt><a href="#findElementFromGroupWithText_new">findElementFromGroupWithText()(groupSelector, textToSearch)</a> ⇒ <code>element</code></dt>
<dd><p>Finds and returns the element that matches the text from the group of selectors</p>
</dd>
<dt><a href="#logConsoleOutput(type)">logConsoleOutput(type)</a> ⇒ <code>array</code></dt>
<dd><p>Returns the console errors from browser</p>
</dd>
</dl>

<a name="load"></a>

## load(url)
loads the url in the browser.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | The url to navigate to. |

<a name="wait"></a>

## wait(selector)
Accepts selector to wait for the element to appear in the DOM and scroll the page to that element in the screen.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| selector | <code>string</code> | The Selector element. |

<a name="click"></a>

## click(selector, [index])
clicks the selector specified and if there are multiple elememts with the same selector it will choose based on the index. Note that it waits until selector appears in the DOM.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| selector | <code>string</code> |  | The Selector element. |
| [index] | <code>number</code> | <code>0</code> | index number |

<a name="setValue"></a>

## setValue(selector, [index], [value])
Set Value in any selector

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| selector | <code>string</code> |  | The Selector element. |
| [index] | <code>number</code> | <code>0</code> | index number |
| [value] | <code>string</code> | <code>&quot;&#x27;&#x27;&quot;</code> | Value to be set in the selector |

<a name="waitForElementToGo"></a>

## waitForElementToGo(selector, [index])
Waits until element is not visible in DOM. Selector will choose based on the index.

**Kind**: global function  

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| selector | <code>string</code> |  | The Selector element. |
| [index] | <code>number</code> | <code>0</code> | index number |

<a name="findElementFromGroupWithText_new"></a>

## findElementFromGroupWithText()(groupSelector, textToSearch) ⇒ <code>element</code>
Finds and returns the element that matches the text from the group of selectors

**Kind**: global function  
**Returns**: <code>element</code> - element - The element which matches the textToSearch from group of groupSelector or returns null if nothing is found  

| Param | Type | Description |
| --- | --- | --- |
| groupSelector | <code>string</code> | The groupSelector element. |
| textToSearch | <code>string</code> | Enter the text to search in elements |

<a name="logConsoleOutput(type)"></a>

## logConsoleOutput(type) ⇒ <code>array</code>
Returns the console errors from browser

**Kind**: global function  
**Returns**: <code>array</code> - array - Returns the console errors from browser  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | Type can be INFO, WARNING, SEVERE. If no type is provided, all messages are returned. |
