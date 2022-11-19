### Resourcese
https://github.com/ZhangMYihua/monsters-rolodex-v2
https://github.com/ZhangMYihua/lifecycles-lesson
https://github.com/ZhangMYihua/crwn-clothing-v2

`some commands`
* npx create-react-app
* npm list -g cowsay  //package lookup
* npm uninstall -g cowsay
* npx cowsay hello //download the latest version, execute and delete

`a class component`
```javascript
class App extends Component{
  constructor(){
    super();
    this.state = {
      name: 'Yihua',
      company: 'ZTM'
    }
  }
  return(
   <H1> Hello {this.state.name}!</H1>
  );
};

<button
 onClick={
  ()=>{
    this.setState({name: 'Andrei}); //shallow merge, only update name in state
  }
 }
...


```
* when pass in an obj into setState => shallow merge
* update state with function
```javascript
...
> this.setState((state, prop)=>{ //first argument is current state.  Both argument are optional
  return {
    name:{firstName: 'Andrei', lastName: 'Neaogie'} //first argument returning the obj for shallow copy
  }
 },
 ()=>{
   console.log(this.state); //this guarantee to print the updated value 
 } //the call back. this will be called after react rendering is complete.
 );
...
```
