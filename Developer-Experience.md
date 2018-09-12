# Developer Experience
Developer experience is super important with so many different frameworks out.  This page will outline how Blazor performs in regards to developer experience.

## Not for Production
The most important note for Blazor is that it is not ready for production.  Microsoft is not sure that this is a product that they want to support long term.  For this reason it is perfect for playing around with WASM and creating small apps like the one in this presentation but it is not ready for you to roll out Blazor in your next critical project.

## CLI
The command line interface for Blazor is great.  The default template they give you gives great examples on how to get started.  The CLI is a great way to have your project run and build because it is a staple for people who write in languages like C, C++, and JavaScript now.  People who work in other modern JavaScript frameworks will feel right at home using the Blazor CLI tool.  The one downside is that even with dotnet watch run it did have a delay as it recompiled the code where the site would just respond with error pages after a change was made.  The tooling should eventually strive to have hot reloading like React or Angular.

## Syntax
Blazor uses the standard C# .NET formatting paradigm.  This allows for people who are already working inside of the C# world to make an easy transition into working with Blazor.  The application uses Razor templating so those individuals with Server Side rendered cshtml pages will feel write at home building Blazor cshtml components.  Unfortunately the current version of Blazor is not very flexible with allowing other code formatting styles.  When you deviate from the defaults of how Visual Studio wants the C# to be formatted it just fails to render.  I'm not sure if this is problem with Razor or a problem with Blazor specifically but the strict formatting makes it very difficult for people who working other languages to make that transition.  C# is very much an outsider when it comes to coding conventions.  I primarily work with JavaScript these days so making the transition to the harsh formatting rules of C# made it just a bit harder to work with because it just isn't intuitive.

## Debugging
We worked in Visual Studio Code as it is the best cross platform experience that you can get when working with Blazor.  Debugging was challenging but possible.  The stack traces from working with Blazor are output to the standard console in the browser just like with JavaScript.  The stack traces are difficult to work through currently and require a lot of reading to figure out what is going on.  This might be because I have more experience debugging in other languages though and I think with time it will become more reasonable.

## Automatic Routing
Our experience with the annotation based routing was amazement followed by frustration.  React and Angular have verbose routing set ups that require config to get this functionality set up.  Blazor handles it by adding an annotation to the top of the file and allowing the compiler to map the routes.  While this is super cool and it cleans up the code significantly there are some weird side effects.  Because it is another one of those great abstractions Microsoft shields you from when things go wrong you don't really know why.  In our case we had a cshtml file named the same as a model and it got confused about what it needed to point to in the routing.  It was difficult to figure out this problem.

## Icons
Couldn't get font awesome icons or bootstrap icons to work for some reason in Blazor.  Not sure why this is but we were able to get other parts of the bootstrap css library working.