## Goals

- Create a visual menu as designed [here](https://www.figma.com/file/uB39YWTCzz6HsVoBJjz7rC/BuildWithUs?node-id=722%3A1660&t=60UZnvPOt9BONuLR-0).

- User can set a profile picture in profile/settings.
- Profile pic is displayed in header.

- **Bonus**: User is asked to provide a profile picture when logging in for the first time.

## Steps

1) Create a page in `matchmaking/frontend/src/pages` called `Profile`. 

2) In `matchmaking/frontend/src/main.tsx`, add a route for Profile with path `/profile`.

3) In Profile page, create a "Change Profile Picture" button that will open a [dialog](https://mui.com/material-ui/react-dialog/) and allow the user to upload a profile picture.  
Use the following as starting code and modify it to look pretty.  
**Note**: Only png, jpeg, and jpg files will be accepted.

``` JavaScript
const ImageForm = () => {
  const [image, setImage] = useState({ preview: "", data: "" });
  const [status, setStatus] = useState("");
  const { state: authState } = useAuthService();

  const handleSubmit = async (e) => {
    e.preventDefault();
    let formData = new FormData();
    formData.append("file", image.data);

    const response = await fetch("http://localhost:5005/users/profile-pic", {
      method: "POST",
      body: formData,
      headers: {
        Authorization: `Bearer ${authState.accessToken}`,
      },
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
    <div>
      <form onSubmit={handleSubmit}>
        <label>
          Choose an image:
          <Input type="file" onChange={handleFileChange} />
        </label>

        <Button type="submit">Upload</Button>
      </form>
      {status && <p>{status}</p>}
      {image.preview && <img src={image.preview} alt="Preview" />}
    </div>
  );
};
```

4) Complete the `get_profile_pic` endpoint to return the user's profile picture. The controller exists but is not tested and the endpoint is missing a route.  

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


