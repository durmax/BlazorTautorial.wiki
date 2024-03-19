https://blazorschool.com/tutorial/blazor-wasm/dotnet7/directives-593490

# @attributes directive

![image](https://github.com/durmax/BlazorTautorial/assets/66137962/6b6f1f4a-4fc7-409f-ad84-ae9c3eaf3644)


# Pass parameters to a C# method from the DOM
`<button type="button" @onclick="_ => ExampleMethodWithoutHtmlEvent(ExampleString)">Example parameterized method without HTML event</button>`
`<button type="button" @onclick="(e) => ExampleMethodWithHtmlEvent(e, ExampleString)">Example parameterized method with HTML event</button>`

# preventDefault
`@<Blazor_event>:preventDefault`
`<input type="checkbox" @onclick:preventDefault />`

# stopPropagation
`<div @onclick:stopPropagation></div>`

