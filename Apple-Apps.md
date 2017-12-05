# Apple Appstore

## Create the app

To create the app we can use the fastlane produce command

```
fastlane produce create --username <apple_id> \
                        --app_identifier <bundle_id> \
                        --app_name <app_name> \
                        --language Spanish \
                        --company_name <company_name> \
                        --team_id <team_id> \
                        --itc_team_name <team name>
```

Create the certificates and provisioning profiles

```
fastlane match appstore --git_url <repository> \
                        --app_identifier <bundle_id> \
                        --username <apple_id> \
                        --team_id <team_id>
```