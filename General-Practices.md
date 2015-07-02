# General Practices
notes: this is a list of guidelines to follow as development on the app continues.

## Overall: all parts of the app
### BE DRY
  If you don't need to repeat something, don't. This applies largely to the routes. If, for example, anything changes with the way that the routes are written or where the routes are hosted, it is important to change as little code as possible to change this. Assume that things will change, because in all likeliness, they will.
### Document your code
   We will be moving quickly, and with that you want to make sure that others can very quickly assess what a section of code is doing. When possible, break up one method into many in order to increase readability.
### Code Review
   We likely do not have enough time to do in depth code reviews, but in the interest of shipping decent code, make sure that someone else on your team looks over your code so they can spot any major errors before you merge.
### Testing
   We also likely won't be writing tests so make sure that you thoroughly test not only your feature, but all of the features that you had to touch while developing that feature. 
## Web
### Admin Features
   For features of the site that will only ever be changed by someone on the fundfest team, some things will be changing frequently(schedule), while some things will remain fairly static(description of event). If things are changing frequently, there should be a way to change them without touching source code or direct database access.
### Mobile Optimization
   I know that we already have apps, but the important distinction to make is that the web should serve as a tool before and after the event, while the app is your guide for while you are at the event.
## Android and iOS Apps
### Limit db hits
   An issue that happens at large events is that so many people in one place can bring data and wireless to a grinding halt. Although I believe there were plans to include wifi, I would still limit the quantity of information you need from the database in order for the app to work. Ideally you would spin up several threads upon opening the app that would collect all of the data. Then you could cache this data until you collected new data.
### Maps
   Avoid half screen maps. If you are going to show a map, make it take the entire screen, or almost all of it.
