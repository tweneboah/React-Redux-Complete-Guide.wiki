## QUICK NOTES: Routing

* We use Link from react-router-router to link to the different of your app but if you want to link to external url you can use the traditional a tag

```js
const Notes = (props) => {
    return (
        <div>
           <h1>Understanding Actions</h1>
                <a href ='https://github.com/' target ='_blank' rel="noopener noreferrer">Actions</a>
        </div>
        
    );
};

export default Notes;
```