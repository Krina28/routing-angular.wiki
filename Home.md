Questions

1. For the lazy loading, we need to create module for it and that need to pass as loadChildren key in route configuration. 
If we want to make whole application with lazy loading route, Do we need to create that many modules folders? 

2. How does angular work for lazy routing internally? 

3. Services in Angular are singleton services. If a service is created using @Injectable({"providedIn" : "root"}), then it is considered as singleton. 
Also, you need to add service in Main module - AppModule file as "providers" : [yourService]. 

If we do both then does it mean we created multiple instance of service and we do not have singleton? 
Only one way is required to create singleton service? either use providedIn syntax or add service in AppModule ?

4. In react. we have getDerivedFromState lifecycle method which provides updated props in case of parent-child component relationship. 
In Angular, we have @Input & @Output for managing parent-child, but how can we access updated values ? what are the ways provided by Angular team?  
- Change detection cycle handles all changes from top to bottom - all the bindings {{}} - interpolation, [()] two way binding, [] = "" property binding, () = "fun()" function binding. 

5. Is it advisable to use ViewEncapsulation modes in angular application? What it does and what are the impacts on production build? 
Most browser don't support, only latest browsers support this. 

6. How RouteGuard works? Managing authentication and interceptor for services. 

INFO - ngIf vs hidden
If we use conditional base rendering with ngIf directive, the Dom elements no longer gets rendered and removed from dom tree where as IF conditional rendering is done based on hidden attribute then each element stays on Dom but doesn't get displayed on screen and you can see that in dom tree. 

Routing INFO - Parameterized URLs must come at the end and named URLs/routes must come at start. Routing algorithm picks in first come first serve manner. 

