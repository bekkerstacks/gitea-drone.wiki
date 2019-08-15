Accessing your Gitea Service on https://gitea.${DOMAIN}:

![image](https://user-images.githubusercontent.com/50801771/63106456-28583080-bf83-11e9-9027-4aba6e47bb3f.png)

Select Register, and you should see some of the options has been pre-populated as we have provided it as environment variables. Review that all the options are of expectation:

![image](https://user-images.githubusercontent.com/50801771/63106606-7c631500-bf83-11e9-8137-47bedf4180ec.png)

Scroll down to "Administrator Account Settings", and provide your admin account details, this should match the user that is provided in the drone user (for admin rights) in [docker-compose.yml](https://github.com/bekkerstacks/gitea-drone/blob/master/docker-compose.yml#L59)

![image](https://user-images.githubusercontent.com/50801771/63106718-c1874700-bf83-11e9-9485-5ea3f4c2defc.png)

You can also provide Email Settings if you would want to make use of email notifications, etc.

After the signup is completed, you will be logged in and redirected to the home screen:

![image](https://user-images.githubusercontent.com/50801771/63106877-1aef7600-bf84-11e9-90e8-01842aec52c2.png)

To add your SSH key, right at the top, select "Profile and Settings", select "Settings" and select "SSH/GPG Keys":

![image](https://user-images.githubusercontent.com/50801771/63107196-d44e4b80-bf84-11e9-98f2-9d1724a92fab.png)

Select "Add Key" under "Manage SSH Keys":

![image](https://user-images.githubusercontent.com/50801771/63107293-ffd13600-bf84-11e9-9404-60c9439f8d81.png)

Now we need to provide Gitea our private SSH key, let's go back to our workstation and create a SSH key:

```
$ ssh-keygen -b 2048 -f ~/.ssh/gitea-demo -t rsa -q -N ""
$ cat ~/.ssh/gitea-demo.pub
ssh-rsa AAAA[truncated]jUlfYASp ruan@Ruans-MacBook-Pro.local
```

I have truncated the output, but copy the full output and paste it in the content section:

![image](https://user-images.githubusercontent.com/50801771/63108132-76bafe80-bf86-11e9-9e51-987d033820d2.png)

And select "Add Key" to save your public key