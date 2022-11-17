### ch 0: site map
![components tree](https://github.com/1688168/React/blob/main/react-state-managing/data/components_tree.png "components tree")
![Home](https://github.com/1688168/React/blob/main/react-state-managing/data/home.png "Home")
![products](https://github.com/1688168/React/blob/main/react-state-managing/data/products.png "products")
![detailed](https://github.com/1688168/React/blob/main/react-state-managing/data/detailed.png "detailed")
![cart](https://github.com/1688168/React/blob/main/react-state-managing/data/cart.png "cart")
![checkout](https://github.com/1688168/React/blob/main/react-state-managing/data/checkout.png "checkout")

### Ch 3: States and API
`App.jsx`
* Error Handling <error boundary>
* Centralize API call in function
* Custom hook for API call
* Loading Status
* How to force delay:
  ```javascript
   "scripts": {
    "start": "run-p start-app start-api",
    "start-app": "cross-env REACT_APP_API_BASE_URL=http://localhost:3001/ react-scripts start",
    "start-api": "json-server --port 3001 --watch db.json --delay 0", /* change delay to larger number to fake delay */
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  ```

* How to use Async API call instead of promise
  ```javascript
  useEffect(
    async function init(){
      try{
        const response = await getProducts("shoes");
        setProducts(response);
      } catch(e){
        setError(e);
      } finally{
        setLoading(false);
      }
    }
  );
  ```
* Async/await is syntactic sugar over promises.
* define custom hook
  ```javascript
  import { useState, useEffect } from "react";

  const baseUrl = process.env.REACT_APP_API_BASE_URL;

  export default function useFetch(url) {
    const [data, setData] = useState(null);
    const [error, setError] = useState(null);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
      async function init() {
        try {
          const response = await fetch(baseUrl + url);
          if (response.ok) {
            const json = await response.json();
            setData(json);
          } else {
            throw response;
          }
        } catch (e) {
          setError(e);
        } finally {
          setLoading(false);
        }
      }
      init();
    }, [url]);

    return { data, error, loading };
  }
  ```

* To Alias a return value from custom hook
  ```
  const {data: product, loading, error} = useFetch("some URL");
  ```
  
  ![inline](https://github.com/1688168/React/blob/main/react-state-managing/data/inline.png "inline")
  ![custom hook](https://github.com/1688168/React/blob/main/react-state-managing/data/custom_hook.png "Custom Hook")
  
### Ch 4: Routing
* How to declare routes
* How to use placeholder
```javascript
export default function App() {
  return (
    <>
      <div className="content">
        <Header />
        <main>
          <Routes>
            <Route path="/" element={<h1>Welcome to Carved Rock Fitness</h1>} />
            <Route path="/:category" element={<Products />} />
            <Route path="/:category/:id" element={<Detail />} />
            <Route path="/cart" element={<Cart />} />
          </Routes>
        </main>
      </div>
      <Footer />
    </>
  );
}

```
* How to read category from URL?

```javascript
import { useParams } from "react-router-dom";
 ...
const { category } = useParams(); //now we extract category from URL

```

* How to use Navigation?
```javascript
import { Link, NavLink } from "react-router-dom";
...
        <li>
            <Link to="/">
              <img alt="Carved Rock Fitness" src="/images/logo.png" />
            </Link>
          </li>
          <li>
            <NavLink activeStyle={activeStyle} to="/shoes">
              Shoes
            </NavLink>
          </li>
          <li>
            <NavLink activeStyle={activeStyle} to="/cart">
              Cart
            </NavLink>
          </li>
       </li>
```
* Link VS NavLink: shows the status with Style

### Ch 5: Shared, Derived, and Immutable State
* Routing
> both detail and cart components need to access cart items 
```javascript
<Routes>
 <Route path="/" element={<h1>Welcome to Carved Rock Fitness</h1>} />
 <Route path="/:category" element={<Products />} />
 <Route path="/:category/:id" element={<Detail addToCart={addToCart} />}/>
 <Route path="/cart" element={<Cart cart={cart} updateQuantity={updateQuantity} />}/>
</Routes>
```
* update state with existing state
```javascript
  function addToCart(id, sku) {
    setCart((items) => { //items is the current state injected by react
      const itemInCart = items.find((i) => i.sku === sku);
      if (itemInCart) {
        // Return new array with the matching item replaced
        return items.map((i) =>
          i.sku === sku ? { ...i, quantity: i.quantity + 1 } : i //how to update current state => use the spread/replace syntax
        );
      } else {
        // Return new array with the new item appended
        return [...items, { id, sku, quantity: 1 }];
      }
    });
  }
```
* Use Function Form to Reference Existing State.
```javascript
//avoid since unreliable
setCount(count+1);

//Prefer this - Use a function to reference existing state
setCount((count) => count +1);

```
* Treat state as immutable. (Value equality VS Reference equality)
* React depends on immutable state to improve performance
```javascript
//obj assign
Object.assign({}, state, {role:"admin"});
              ^ create an empty object
                          ^ then add these properties

// copy via spread
const newState = {...state, role:"admin"};
                            ^ valies on the right, override values on the left

const newUsers = [...state.users];

// both obj assign and copy by spread are "Shallow Copies" => avoid nested objects
```
* local storage
```javascript
  const [cart, setCart] = useState(() => { //Default values are evaluated on every render (used only on default), use function -> lazy evaluated
    try {
      return JSON.parse(localStorage.getItem("cart")) ?? []; //store state to local storage
                                                   // ^^ nullish coalescing operator -> if the left-hand side is null or undefined, 
                                                   // use the value on the right
    } catch {
      console.error("The cart could not be parsed into JSON.");
      return [];
    }
  });

  useEffect(() => localStorage.setItem("cart", JSON.stringify(cart)), [cart]);
```

### ch 6: Form Validation
```javascript
//declare a state with obj
// Declaring outside component to avoid recreation on each render
const emptyAddress = { //this is outside of component "checkout"
  city: "",
  country: "",
};

export default function Checkout({ cart, emptyCart }) { //in component
  const [address, setAddress] = useState(emptyAddress);
  ...
```
* React garbage collect the event before the call back is fired.  With functional set state, React deletes the event before we can access it.
```javascript
  function handleChange(e) {
    //this is not required on/after React 17
    e.persist(); // persist the event << this is required when using event in function form of setState
    setAddress((curAddress) => {
      return {
        ...curAddress,
        [e.target.id]: e.target.value,  //using event in function-setState
      };
    });
  }

```
* state Enums
```javascript
const STATUS = {
  IDLE: "IDLE",
  SUBMITTED: "SUBMITTED",
  SUBMITTING: "SUBMITTING",
  COMPLETED: "COMPLETED",
};
```

* derived state
```javascript
  // Derived state
  const errors = getErrors(address);
  const isValid = Object.keys(errors).length === 0; //check if an obj is empty
```

* loop over an obj
```javascript
 {!isValid && status === STATUS.SUBMITTED && (
        <div role="alert">
          <p>Please fix the following errors:</p>
          <ul>
            {Object.keys(errors).map((key) => {
              return <li key={key}>{errors[key]}</li>;
            })}
          </ul>
        </div>
 )}
```

### ch 7: State via Refs
* Reference an HTML element
* Store a value that's stable between renders
* Can mutate the ref's value directly
* Don't cause a re-render when they change

> How to choose Uncontrolled VS Controlled element?

> How to compare two array:
```javascript
function areEqual(array1, array2) {
  return (
    array1.length === array2.length &&
    array1.every((value, index) => value === array2[index])
  );
}
```
### ch 8: useReducer
* Reducer: a function that returns new state when passed an action
* a pure function (defined outside of the component) that accepts state and an action and returns the new state.
```javascript
const initialState = {count:0};
function reducer(state, action){//a pure function
  switch (action.type){
    case 'increment':
      return {count: state.count+1};
    case 'decrement':
      return {count: state.count - 1};
    default:
      throw new Error();
  }
}

function Counter(){
  const [state, dispatch] = useReducer(reducer, initialState)
  return(
   <>Count: {state.count}<>
   <button onClick={()=>dispatch({type: 'decrement'})}>-</button>
  );
}

```

```javascript
export default function cartReducer(cart, action) {
  switch (action.type) {
    case "empty":
      return []; //whatever returned from reducer is the new state
    case "updateQuantity": {
      const { quantity, sku } = action;
      return quantity === 0
        ? cart.filter((i) => i.sku !== sku)
        : cart.map((i) => (i.sku === sku ? { ...i, quantity } : i));
    }
    case "add":
      const { id, sku } = action;
      const itemInCart = cart.find((i) => i.sku === sku);
      if (itemInCart) {
        // Return new array with the matching item replaced
        return cart.map((i) =>
          i.sku === sku ? { ...i, quantity: i.quantity + 1 } : i
        );
      } else {
        // Return new array with the new item appended
        return [...cart, { id, sku, quantity: 1 }];
      }
    default: //invalid action type
      throw new Error("Unhandled action " + action.type);
  }
}

```
### ch 9: Context
* create context
```javascript
import React, { useReducer, useEffect, useContext } from "react";
import cartReducer from "./cartReducer";

const CartContext = React.createContext(null);
...


export function useCart() {
  const context = useContext(CartContext);
  if (!context) {
    throw new Error(
      "useCart must be used within a CartProvider. Wrap a parent component in <CartProvider> to fix this error."
    );
  }
  return context;
}
```

### ch 10: Class Components
> * how to consume hook in class component?
1. convert class to a function
2. Pass hook data/function down from parent via props
3. wrap the hook

* declaring state in class component
```javascript
export default class Checkout extends React.Component {
  state = { //using class field
    address: emptyAddress,
    status: STATUS.IDLE,
    saveError: null,
    touched: {},
  };
...

* The "this" keyword's context is bound to the call site
* Arrow functions inherit the "this" context of the enclosing scope