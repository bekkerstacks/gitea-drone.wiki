Service containers allows you to spin up a service container such as mysql, nats, redis, etc. Then you can have a service available during the pipeline execution to test against.

Edit the `.drone.yml` with this pipeline:

```
kind: pipeline
name: default

steps:
  - name: test
    image: ruby:2
    commands:
      - gem install nats
      - nats-pub -s tcp://nats:4222 greeting 'hello'
      - nats-pub -s tcp://nats:4222 greeting 'world'

services:
  - name: nats
    image: nats:1.3.0
    ports:
      - 4222
      - 8222
```

Then we will see the service being provisioned:

<img width="1095" alt="image" src="https://user-images.githubusercontent.com/567298/63384101-7794cb80-c39e-11e9-8844-a3289349e76e.png">

Once the service is available, we will have our test step that test against our service:

<img width="1095" alt="image" src="https://user-images.githubusercontent.com/567298/63384057-61870b00-c39e-11e9-9ea1-a3165d4e0edb.png">

More examples available at [docs.drone.io/examples](https://docs.drone.io/examples/)
