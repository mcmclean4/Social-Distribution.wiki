test_setup.py will run before each test case. 

To run the test cases, run these commands in the app/ directory:
```
docker compose build
docker compose up -d
docker exec -it w25-project-mod-cornsilk-social-1 python manage.py test social.tests
```

To run a single test file, like test_following_friends for example, run:
```
docker exec -it w25-project-mod-cornsilk-social-1 python manage.py test social.tests.test_following_friends
```
