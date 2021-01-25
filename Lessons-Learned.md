I want to jot down learnings here through my LWC journey. Not all of them are specific to LWC but all are related in some way.

I hope these concepts help you get started with LWC because it's more than just understanding the framework - it's also understanding where Salesforce is going with SFDX, and specifically `sfdx-cli` and VScode.

1) You have to use `sfdx-cli` to deploy LWC to an org, but most of the pain is taken by VSCode.
    - Forget the trailheads, these docs for [getting started](https://developer.salesforce.com/tools/vscode/en/getting-started/install) give you a better end to end knowledge.

2) Scratch orgs / Packages aren't required to work with LWC, you can do the [org development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models/#org-development-model) which uses sandboxes.

3) Use a package manager (npm, yarn etc) to install `sfdx-cli` globally.
    - Many times you'll want finite control over which version to (re)install because Salesforce...

4) Brush up on JS fundamentals before reading LWC code:
    - Free intro to `You Don't Know JS`, [1st edition](https://github.com/getify/You-Dont-Know-JS/blob/1st-ed/README.md), [2nd edition but only first two books](https://github.com/getify/You-Dont-Know-JS#titles).
    - MDN web docs for Basics:
        - [JS basics](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/JavaScript_basics), [looping](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration), [functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions), [expressions/operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_Operators), JS Object [high level](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects) and [low level](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Details_of_the_Object_Model) overviews, [keyed collections](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Keyed_collections), and [promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises).
    - MDN web docs for Intermediate:
        - [Data structures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures), [async/await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function), [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) + [filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter) + 
[reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) and [sample article on why they are staples](https://medium.com/@bojangbusiness/javascript-functional-programming-map-filter-and-reduce-846ff9ba492d).

5) ES6 (JavaScript 2015, like car model years) was the 2nd major revision of JS and everything after is "modern" JS.
    - Any reference docs using ES6 just means "JavaScript after 2015".

6) Events in JavaScript can be confusing at first. Couple of good resources:
    - Events up, Props (and @api methods) down trailhead [here](https://trailhead.salesforce.com/en/content/learn/modules/lightning-web-components-basics/handle-events-in-lightning-web-components).
    - Inter-component [event architecture](https://developer.salesforce.com/blogs/developer-relations/2017/04/lightning-inter-component-communication-patterns.html) (Ignore the aura syntax, look at just the intention of the event architecture).
    - Inter-technology [event architecture](https://developer.salesforce.com/blogs/developer-relations/2017/01/lightning-visualforce-communication.html).
    - Official LWC [docs around events](https://developer.salesforce.com/docs/component-library/documentation/en/lwc/lwc.events) are worth reviewing in detail (and bookmarking as you learn).

4) 