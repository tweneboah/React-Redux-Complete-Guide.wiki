# Life Cycle -use v2-Lifecyle repo

* This is the flow.
* When the app is launched the constructor runs first
* follow by the render method and **componentDidMount()**

* componentDidMount() only runs once 
* but for the render() it runs at any time the state changes

## Proper way of making Ajax Call

* Add addition property to the state like say isLoading : 'false'
* In the componentDidMount update the isLoading:'true' and then make a conditional state. Chectk the 
  ProperWayMakingAjaxCall component for the code
* We make ajax call in componentDidMount()