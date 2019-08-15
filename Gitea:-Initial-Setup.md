Accessing your Gitea Service on https://gitea.${DOMAIN}:

![image](https://user-images.githubusercontent.com/50801771/63106456-28583080-bf83-11e9-9027-4aba6e47bb3f.png)

Select Register, and you should see some of the options has been pre-populated as we have provided it as environment variables. Review that all the options are of expectation:

![image](https://user-images.githubusercontent.com/50801771/63106606-7c631500-bf83-11e9-8137-47bedf4180ec.png)

Scroll down to "Administrator Account Settings", and provide your admin account details, this should match the user that is provided in the drone user (for admin rights) in [docker-compose.yml](https://github.com/bekkerstacks/gitea-drone/blob/master/docker-compose.yml#L59)

![image](https://user-images.githubusercontent.com/50801771/63106718-c1874700-bf83-11e9-9485-5ea3f4c2defc.png)

You can also provide Email Settings if you would want to make use of email notifications, etc.

After the signup is completed, you will be logged in and redirected to the home screen:

![image](https://user-images.githubusercontent.com/50801771/63106877-1aef7600-bf84-11e9-90e8-01842aec52c2.png)

