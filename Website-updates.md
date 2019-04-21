- Go to the correct folder

```
cd /Documents/Github/OutWebsite
```

- Run the website locally (it will be available [here](http://localhost:1313/)

```
hugo server -w
```

- Render website into public/

```
hugo
```

- Commit changes and push

```
cd public
git pull
git status
git add .
git commit -a -m "Message"
git push
```

Note: more details at [Hugo documentation](https://gohugo.io/getting-started/usage/)