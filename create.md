Now how do we actually figure out where everything is and contribute? Start by going to

front/app/src

Note, for the rest of this tutorial the files will be relative to this folder.

You'll notice a bunch of sub folders. As a practice example lets have you build our autosave drafts feature. First we need to interface with some external library or tool, like localStorage in the browser. There is a service for that in

./services/storage.ts

Open it up and you will notice it is quite simple. It provides a class to get and put some item. If you wanted to add your own class this is where you would add your own custom logic.

The important thing to note is the `static _()` underscore code. This will let us uniformly export it to be consumed by other parts of Minds. So make sure you always have this factory function which instantiates the service. Then lets make it available by opening up

./services/providers.ts

This file will automatically include your new service elsewhere. All you have to do is add an `import` statement near the top that points to your typescript file - like how we already do with the storage file. Then at the bottom add yourself to the array, like this:

```
   ,{
     provide: NameOfYourServiceHere,
     useFactory: NameOfYourServiceHere._,
     deps: []
   },
```

Replace `NameOfYourServiceHere` with the name you gave it in the import statement (which referenced the new service file your dded). See how the `useFactory` now points to the underscore function? That is why having it in your typescript service file is important.

Now finally, we can actually use it somewhere! For example, lets update the status update controller on the newsfeed homepage. Open up...

./controllers/newsfeed/poster

You'll see a `poster.html` file and a `poster.ts` file. First open up the `poster.ts` and do two things:

1. Add an import statement for your service near the top. Note: This is only needed to keep typescript happy.
2. In the Poster class constructor, include the Angular injection by adding to the end of the parameter `, public storage: Storage){` (or switch `Storage` to `NameOfYourServiceHere`) which will grab from the providers the service you want. You of course can decide to make it private or public.

Now in the `poster.html` lets add a binding. Look for the textarea and add an Angular `(keyup)="myMethod(message)"` which will get called back in the `poster.ts` file where we now add our receiver method near the bottom of the class:

```
myMethod(message){
  console.log("The user typed:", message)
  // now you can use the `storage` service, like `storage.put('status', message)`
}
```
To autosave the status update to storage on every key stroke of the user!

To test if your service was added, provided, injected, and bound you will want to test it in your browser app. You will first need to rebuild to include your edits, do that by running `gulp build` and maybe `gulp build.index` in your command line in the root `front` folder. Note, this might take a while.

Load but the app in your browser at `dev.minds.io` although warning - often you will need to HARD refresh the browser, a regular refresh doesn't work. Of course make sure Minds is running with `vagrant up` in the root Minds folder.

Once the app loads go to the news feed and type something into the status update form, you should now see your console.logs in the developer panel (make sure to open it up).

If it didn't work, go back through the above steps and fiddle with your code to make sure they match as necessary. Or give us a shout out on what step went wrong so we can help you.

If it worked, congrats! The point of this tutorial was a hands on example that should be applicable to adding features and improvements to other places in Minds. If you get stuck or have any questions be sure to send us a message. We are just glad to have you here. :)