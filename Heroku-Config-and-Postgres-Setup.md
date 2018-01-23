### # Config

(venv) F:\OPEND>heroku config:set APP_SETTINGS=config.ProductionConfig --remote
heroku
Setting APP_SETTINGS and restarting opend1... done, v5
APP_SETTINGS: config.ProductionConfig

(venv) F:\OPEND>
### # Postgres

(venv) F:\OPEND>heroku config
=== opend1 Config Vars
DATABASE_URL: postgres://zblmmampdrhwem:095f461062751a3e32e5d18e78998a8dab283f23
ba8e1521de30b7e15aed5f7f@ec2-54-163-237-249.compute-1.amazonaws.com:5432/d3t9ndu
b2b1afo

(venv) F:\OPEND>heroku run export APP_SETTINGS="config.DevelopmentConfig"
Running export APP_SETTINGS=config.DevelopmentConfig on opend1... up, run.6165 (
Free)

Just copy the output from above.
(venv) F:\OPEND>heroku run export DATABASE_URL="postgres://zblmmampdrhwem:095f461062751a3e32e5d18e78998a8dab283f23ba8e1521de30b7e15aed5f7f@ec2-54-163-237-249.compute-1.amazonaws.com:5432/d3t9ndub2b1afo"
