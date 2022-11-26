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
* promise
```javascript
const myPromise = new Promise(resolve, reject)={
  if(false){
    setTimeout(()={
      resolve('I have succeeded'); //call resolve after 1 sec
    }, 1000);
  }else{
    reject('I have failed')
  }
}

myPromise.then(value => console.log(value) + '!!!!!');
         .then(newValue => console.log(newValue))
         .catch(rejectValue=>console.log(rejectValue));
```
* async/await
```javascript
const myAsyncFunction = async () => {

 try{

    const userResponse = await fetch('https://jsonplaceholder.typicode.com/users')
    //...  wait until above complete
    const users = await usersResponse.json();
    const firstUser = users[0];
    console.log(firstUser);
    const secondUser = users[1];
    console.log(secondUser);
  
    const postsResponse = await fetch(
     'https://jsonplaceholder.typicode.com/posts?userId=' + secondUser.id
    );
    const posts = await postsResponse.json();
    console.log(posts);
 catch(err){
    console.log(err);
 }

}


```

### Routing:
* outlet: the location to render nested route.

```javascript
const App = () => {
  return (
    <Routes>
      <Route path='/' element={<Navigation />}>
        <Route index element={<Home />} />       //index as the default page to display when going to "/"
        <Route path='shop' element={<Shop />} /> //siblings tabs to be displayed in "outlet"
        <Route path='sign-in' element={<SignIn />} />
      </Route>
    </Routes>
  );
};
```