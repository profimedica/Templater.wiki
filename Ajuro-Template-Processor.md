_You might also be interested in my [Business Processor](https://github.com/profimedica/BusinessProcessor/wiki/Ajuro-Business-Processor) - A tool that can bring light in your DB._

***
## Links
**Code**: [https://github.com/profimedica/Templater](https://github.com/profimedica/Templater)

**Demo**: [https://github.com/profimedica/Templater/blob/master/Advanced/index.html](https://github.com/profimedica/Templater/blob/master/Advanced/index.html)

**C# Embeded** [https://marketplace.visualstudio.com/items?itemName=profimedica.SmartDeveloper](https://marketplace.visualstudio.com/items?itemName=profimedica.SmartDeveloper)

**Or**: [Use it as a tool](https://profimedica.github.io/Templater/JS_Embedable/index.html?processor=TabbedToTable)  to generate Wiki table from tab separated values.
***
## Syntax

| Marker | Doc | Obs |
| --- | --- | --- |
| @{...}@ | Replace with actual value | |
| @[...]@ | Replace with lowercase value | |
| @^...^@ | Ignore on first line | Used for enumerations: A and B and C |
| @## expression ##@ | Print expressionresult | All purpose |
| @\~Expression\~@\~Output\~@ | Conditional Fragment | Outout is ignored when condition is not evaluated in JavaScript as true |
| === Vars begin | Data Model | === Vars end |
| === Fragment A begin 15 | Code Section | Print 15 times the fragment A  |
| @\`\`Dic\`\`@\`\`?\`\`@ | Translated Lookup | Translate actual value according to Dic dictionary |
***
## Examples


***
## Usage
With this template processor you can generate hundreds of lines of code easier, faster and without errors. 

### Why?

Instead of writing similar blocks of code for each entity, invest time and effort in each variable, you can write a reusable text template.

### How it works?

The text templates consists of _code sections_. 

_Code Sections_ can occur in sequences or as children of other _Code Sections_. 

Each _Code Section_ has a name. If the data model contain an object with the same name, the _Code Section_ will be replicated for each of it's child objects. The variables will be replaced with the values of those child objects accordingly.

You can define _Conditional Fragments_ in the template.

A _Conditional Fragment_ contain a JavaScript condition that will be evaluated by your browser after the variable names where replaced with variable values. This way, you can create value specific algorithms, giving you unlimited power.

_Conditional Fragments_ can not contain child _Conditional Fragments_ in this implementation.

_Variable Dictionary_ are something that can make your template burn.

Let me explain with this example: You crate a template for both C# and SQL for your entities. But you know the DB data types are different than the C# data types. With a _Variable Dictionary_ you just define the mapping between the data types. This template processor will consider your mapping when you require it. Is so simple!

### Template Example

A template that will generate upsert functions:

[https://github.com/profimedica/Templater/blob/master/Templates/SQL/UpsertProcedure.txt](https://github.com/profimedica/Templater/blob/master/Templates/SQL/UpsertProcedure.txt)

### Used in...

The **Smart Developer** Visual Studio Extension is using the embedable version of **Ajuro Template Manager** to generate C# projects and manage the service entities across multiple code files:

[https://marketplace.visualstudio.com/items?itemName=profimedica.SmartDeveloper](https://marketplace.visualstudio.com/items?itemName=profimedica.SmartDeveloper)

### Planned for version  2.0

Updated precedence of operators

Multiline conditional fragments

Conditional external fragments inclusion

Model ignore for fragments flags