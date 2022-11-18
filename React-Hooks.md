### Sitemap:
![main](https://github.com/1688168/React/blob/main/react_rcs/hooks_main.png "main")
![speakers](https://github.com/1688168/React/blob/main/react_rcs/hooks_speakers.png "speakers")

### Resources
* https://github.com/pkellner/pluralsight-course-using-react-hooks
* a simple component
```javascript
import React, { useState } from 'react';

const InputElement = () => {
  const [inputText, setInputText] = useState('');
  const [historyList, setHistoryList] = useState([]);

  return (
    <div>
      <input
        onChange={(e) => {
          setInputText(e.target.value);
          setHistoryList([...historyList, e.target.value]);
        }}
        placeholder="Enter Some Text"
      />
      <br />
      {inputText}
      <hr />
      <br />
      <ul>
        {historyList.map((rec) => {
          return <div>{rec}</div>;
        })}
      </ul>
    </div>
  );
};

export default InputElement;
```
* useEffect(func, []) //take a function (componentDidMount, componentUpdate).  func returns a function (componentUnmount).