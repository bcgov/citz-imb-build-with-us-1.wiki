## Goals

- User can set a profile picture in profile/settings.
- Profile pic is displayed in header.

- **Bonus**: User is asked to provide a profile picture when logging in for the first time.

## Steps

1) Create a page in `matchmaking/frontend/src/pages` called `Profile`. 

2) In `matchmaking/frontend/src/main.tsx`, add a route for Profile with path `/profile`.

3) In Profile page, create a "Change Profile Picture" button that will open a [model](https://mui.com/material-ui/react-modal/) and allow the user to upload a profile picture.  
Use the following as starting code and modify it to look pretty.  
**Note**: Only png, jpeg, and jpg files will be accepted.

``` JavaScript
const ImageForm = () => {
  const [image, setImage] = useState({ preview: "", data: "" });
  const [status, setStatus] = useState("");

  const handleSubmit = async (e) => {
    e.preventDefault();
    let formData = new FormData();
    formData.append("file", image.data);
    const response = await fetch("http://localhost:5005/users/profile-pic", {
      method: "POST",
      body: formData,
    });
    if (response) setStatus(response.statusText);
  };

  const handleFileChange = (e) => {
    const img = {
      preview: URL.createObjectURL(e.target.files[0]),
      data: e.target.files[0],
    };
    setImage(img);
  };

  return (
    <div className="App">
      <h1>Upload to server</h1>
      {image.preview && <img src={image.preview} width="100" height="100" />}
      <hr></hr>
      <form onSubmit={handleSubmit}>
        <input type="file" name="file" onChange={handleFileChange}></input>
        <Button type="submit">Submit</Button>
      </form>
      {status && <h4>{status}</h4>}
    </div>
  );
};
```

4) Create an endpoint to return the user's profile picture. Profile pictures are stored in `matchmaking/backend/images` and are prefixed with the user's guid. Remember to handle the case where the user has not set a profile picture.  
You can use the following as a guide, but it is not a full example.

``` JavaScript
const path = require('path');

app.get('/image', (req, res) => {
  res.sendFile(path.join(__dirname, 'images/example.jpg'));
});
```

5) In `matchmaking/frontend/src/layout/Header.tsx`, add an [avatar](https://mui.com/material-ui/react-avatar/) next to the user's name. Make a request to the api to get the user's profile picture to display.  
The following code may help you, but it will require some changes, including the correct api endpoint, and to make use of the avatar component.

``` JavaScript
const ImageDisplay = () => {
  const [imageSrc, setImageSrc] = useState(null);

  useEffect(() => {
    axios.get('http://localhost:3000/image')
      .then(response => {
        setImageSrc(URL.createObjectURL(new Blob([response.data])));
      });
  }, []);

  return (
    <div>
      {imageSrc ? <img src={imageSrc} alt="Image" /> : <p>Loading...</p>}
    </div>
  );
};
```


***


**[BONUS]**: Ask the user if they would like to add a profile picture when they log in for the first time. Use a model. You may need to modify parts of the backend as well.

_Hint:_ The activate endpoint in auth controller is where a user is "activated" when they first sign in.


