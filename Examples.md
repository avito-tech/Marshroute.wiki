###Best practices for supporting `Deeplink`s

A generally asked question is how to switch tabs using `Marshroute`. It is simple. You just cannot do it, because changing tabs is not a transition between modules, that is tracked by `Marshroute`. Why? Because usually you do not need to save history of such transitions, so we decided to postpone this feature implementation (probably forever).

The requirement to change tabs appeared with the beginning of `DeepLink`s support. We change tabs programatically and out of `Marshroute` knowledge.


First of all, we have a root module called `Application`. It is represented via a root `UITabBarController`.
Its `Presenter` plays an important role in coordinating tabs state.

First of all `ApplicationPresenter` decides whether a user can select a tab, because this tab may require authorization. In such cases `ApplicationPresenter` displays the `Authorization` module and waits for it callback to programmatically select a requested tab if a user passes authorization.

Secondly, `ApplicationPresenter` is a starting point for changing application's navigation state in response to `DeepLink`s. That means all `DeepLink` handlers ask `ApplicationPresenter` to show some module via a related protocol.

For example, lets pretend we have a `ChannelDeepLinkHandler` which gets invoked in response to a `com.myapp://channels?channelId=1234` `DeepLink`. This `DeepLink` leads to a chat with some another user (we call them `channel`s). So the purpose of that `DeepLink` handler is to show `Channel` module. This `DeepLink` handler is simple, because it does not have to load or fetch any data before proceeding, because it can get all required info right from the `DeepLink`. There may be more complicated situations, where the `DeepLink` handler will send some requests to the server to update the data in the cloud. We will consider tho most simple case.

As mentioned earlier, all `DeepLink` handlers ask `ApplicationPresenter` to change application's navigation state., So `ChannelDeepLinkHandler` gets `ApplicationPresenter` injected. However, `DeepLink` handlers should not know about the modules as types. That is because `DeepLink` handlers are services and services can know only about other services. By contrast, modules can know about other modules and about services as well.

That is why we close the `ApplicationPresenter` type via a protocol type called `ChannelDeepLinkHandlerHelper`. In our case there will be only one method in that protocol: `func showChannel(channelId: String)`. The `ApplicationPresenter` will conform to that protocol and that is where the magic will take place.

`ApplicationPresenter` may decide to switch tab before proceeding. There are some edge cases in programmatic tab changing.

1. Let's pretend your current tab's module hides the tab bar (usually on push) and the target module does not hide it. If we change the tab to show `Channel` module, the user will get frustrated after changing the tab back, because the tab bar will suddenly get hidden.
1. Your current tab may have one or more modally presented modules. They are definitely likely to be dismissed prior to changing tabs, because `UIKit` will just not work fine unless you do that.

Moreover, your currently displayed module may already be an instance of `Channel` module. It is a common practice to dismiss old `Channel` with a new one. So we come up with a requirement of tracking modules depending on their relation to `DeepLink`s and their features of hiding the tab bar.

That is how the `showChannel` implementation may look like this:

```
func showChannel(channelId: String) {
    router.popToTabBarAtTab(currentTab) // (1)
        
    view?.setSelectedTab(.Channels) // (2)
        
    router.dismissDeepLinkDrivenModule(
        name: .Channel,
        atTab: .Channels
    ) // (3)
        
    router.showChannel(channelId) // (4)
}
```

Here is the detailed explanation of the steps

1. Dismiss all modally presented modules. Pop to a last module having the tab bar always displayed
1. Change the selected index of your `UITabBarController`
1. Dismiss currently displayed instance of `Channel` module if exists
1. Finally, show the `Channel` module

Here the `ApplicationPresenter` does not know about the `Channel` module as a type and refers to it via an enumeration (we call it `DeepLinkDrivenModuleName`). This enumeration contains names of modules that either show tab bar or may be opened via `DeepLink`. So `ApplicationPresenter` takes control over navigation state, but in a declarative fashion.

The `ApplicationRouter` also forwards control to an injected service. You can find a simplified example of that service in the demo project (see [ModuleRegisteringServiceImpl](https://github.com/avito-tech/Marshroute/blob/e63b128fdd09b1ccaf0ed7863fa782e673cae339/Example/NavigationDemo/Common/Services/ModuleRegisteringService/ModuleRegisteringServiceImpl.swift)). In Avito we have a slightly more complicated version of this service to satisfy `DeepLink`-driven behaviors. 

In general, the service stores information about modules. It receives this from the assemblies of those modules. You can find the demo of such process in the demo project (see [AdvertisementAssemblyImpl](https://github.com/avito-tech/Marshroute/blob/c7c70e9657a8267ea8f597f5e0b83846ff391db0/Example/NavigationDemo/VIPER/Advertisement/Assembly/AdvertisementAssemblyImpl.swift))

Here are main responsibilities of this module-tracking service:

1. Store the information about modules: their names, router seeds, transition handlers and tab presentation styles. 
1. Compute the tab for a newly registered module
1. Compute which modules should to be dismissed for a concrete tab (e.g.: to make tab bar visible) and invoke methods from `TransitionsHandler` protocol to alter the navigation state of the application.
1. Control module duplicates via computing distance between modules.
1. Disable animations during `popToTabBarAtTab(_:)` or `dismissDeepLinkDrivenModule(_:)` calls (via implementing `TransitionsCoordinatorDelegate` protocol)


In Avito we have much more complicated `DeepLink`s, which may interrupt current flow, start a new flow of several modules, wait for a completion of the whole flow to notify the server and return the navigation state to the state before interrupting. In such cases previous flows can become invalid (because they may display outdated information), so the `DeepLink` handler invokes completion closures to reload the data. Previous flow's state restoration is valuable only in cases where the tab is not changed during `DeepLink` handling, because modules of those tabs may become deallocated after popping to tab bar, for instance. The module-tracking service takes part in registering flows as well, but the explanation of this process is out of scope of this wiki page. All I can say, that it this feature was not a big deal to implement and the whole architecture did not suffer.
