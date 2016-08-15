### Async task
Pretty basic stuff, but this is how you run an async task with the FAWE TaskManager
```Java
TaskManager.IMP.async(new Runnable() {
    @Override
    public void run() {
        // Do stuff here?
    }
});
```

### Sync task
With the FAWE TaskManager to you can switch to the main thread (from an async one) and run a task.

``` Java
// E.g. Get a player's inventory but you are currently on an async thread, and the method isn't safe to use.
PlayerInventory inventory = TaskManager.IMP.sync(new RunnableVal<PlayerInventory>() {
    @Override
    public void run(PlayerInventory value) {
        this.value = player.getInventory();
    }
});
```

___When to do this?___
 - The method you want to call isn't safe to use async
 - The are performance issues with doing the task async