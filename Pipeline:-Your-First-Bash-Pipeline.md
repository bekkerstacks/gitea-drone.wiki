Create a New Repository, select "New File" to create the drone config `.drone.yml`:

<img width="1096" alt="image" src="https://user-images.githubusercontent.com/567298/63382843-e0c70f80-c39b-11e9-9a4e-d40fb12219cf.png">

Supply the drone config for `.drone.yml`:

```
kind: pipeline
name: default
steps:
  - name: hello
    image: alpine
    commands:
      - echo "hello, world"

  - name: goodbye
    image: alpine
    commands:
      - echo "goodbye"
```

Then select "Commit changes", then you will have the following:

<img width="1090" alt="image" src="https://user-images.githubusercontent.com/567298/63382987-40251f80-c39c-11e9-832a-fd366bde1aa0.png">

Then head over to https://drone.${DOMAIN}, login and sync, then you should have something like this:

<img width="1098" alt="image" src="https://user-images.githubusercontent.com/567298/63383142-91351380-c39c-11e9-86a3-fdc2ff533fab.png">

Select activate, activate repository, then review the repository configuration, which will look more or less like this:

<img width="1096" alt="image" src="https://user-images.githubusercontent.com/567298/63383424-0bfe2e80-c39d-11e9-9042-0874a3183f5c.png">

Then select save. Head back to https://gitea.${DOMAIN}, head over to the repository and make a commit to master (update the readme.md as an example), then when you look at drone, you should see your pipeline triggering the build:

<img width="1095" alt="image" src="https://user-images.githubusercontent.com/567298/63383613-6a2b1180-c39d-11e9-9761-4d1e72b283f1.png">

You can also trigger steps on specific events:

```
kind: pipeline
name: default

steps:
  - name: test
    image: alpine
    commands:
      - echo test1
      - echo test2
    when:
      event:
        - push
        - pull_request

- name: build
    image: alpine
    err_ignore: true
    commands:
      - echo building
    when:
      event:
        - push
      branch:
        - master
        - stage
        - development
```