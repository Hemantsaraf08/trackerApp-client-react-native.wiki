![](https://github.com/Hemantsaraf08/trackerApp-client-react-native/blob/main/navigation%20outside%20react%20app.png)

### 1st function, to be used in App.js by <App/> component
<pre>
<code>
export const setNavigator=nav=>{
    navigator=nav
}
</code>
</pre>

### 2nd function to be used everywhere for routing
<pre>
<code>
export const navigate=(routeName, params)=>{
    //This function is to be used everywhere outside of react-native <App/> comp.
    //basically we are dispatching actions to navigate to desired routeName with desired params
    navigator.dispatch(
        NavigationActions.navigate({
            routeName, 
            params
        })
    )
}
</code>
</pre>

### In App.js, pass a reference to navigator obj. Refer App.js
