Select your "Dashboard", then from the right, select "+" and select "New Repository":

![image](https://user-images.githubusercontent.com/50801771/63108386-02cd2600-bf87-11e9-9f7d-6216d5ae75ac.png)

After I provided the name of my git repository, I select "Create", and you should see a view like this:

![image](https://user-images.githubusercontent.com/50801771/63108462-3740e200-bf87-11e9-8c82-3719e615d904.png)

As you see I selected the "SSH" section to clone the repository and I will clone the repository to my laptop. First we need to add our SSH Private Key to our ssh-agent:

```
$ eval $(ssh-agent -t 43200)
$ ssh-add ~/.ssh/gitea-demo
```

Now let's clone our git repository:

```
$ git clone ssh://git@gitea.demo.rbkr.xyz:2222/rbekker87/hello-world.git
```

Change into the cloned repository, create a readme and push it back to our repository:

```
$ cd hello-world
$ touch README.md
$ echo '# hello-world' > README.md
$ echo 'this is my first repository' >> README.md
$ git add README.md
$ git commit -m "initial commit"
$ git push origin master
```

Now when we refresh our repository ui, we will see our changes in gitea:

![image](https://user-images.githubusercontent.com/50801771/63109151-ce5a6980-bf88-11e9-8dd5-92d3a8cdab69.png)