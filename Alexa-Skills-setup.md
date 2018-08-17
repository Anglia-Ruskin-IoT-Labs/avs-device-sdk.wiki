# 1. Create Accounts for Alexa Skills kit and Amazon Lambda Registration
* Register to [Lambda](https://portal.aws.amazon.com/billing/signup?redirect_url=https%3A%2F%2Faws.amazon.com%2Fregistration-confirmation#/start).
* Register at the [Amazon Developer Account Registration Page](https://www.amazon.com/ap/register?clientContext=132-4151364-1791408&openid.identity=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&siteState=clientContext%3D147-2432329-9096213%2CsourceUrl%3Dhttps%253A%252F%252Fdeveloper.amazon.com%252Falexa%2Csignature%3Dnull&marketPlaceId=ATVPDKIKX0DER&language=en_US&pageId=amzn_developer_portal&openid.return_to=https%3A%2F%2Fdeveloper.amazon.com%2Falexa&prevRID=JMQVA5X4Z95BK5T4ZXB5&openid.assoc_handle=mas_dev_portal&openid.mode=checkid_setup&prepopulatedLoginId=&failedSignInCount=0&openid.claimed_id=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0%2Fidentifier_select&openid.ns=http%3A%2F%2Fspecs.openid.net%2Fauth%2F2.0)

# 2. Create a skill for the iMirror

* Create a new custom skill, with name 'iMirror' on this link: [Skills Console](https://developer.amazon.com/alexa/console/ask).
* Add Skill Invocation Name as 'imirror from anglia ruskin' at the 'Interaction Model' menu point.
* Add a Slot named 'COMMANDS' with values 'on', 'off, 'show' and 'hide'
* Add a Slot named 'ITEMS' with values 'news, 'clock', 'time', 'weather', 'guide', 'sensors', 'everything'
* Create Intent named 'CommandMirror' with sample utterances: 'turn the {item} {state}', 'turn {item} {state}', '{state} me the {item}', '{state} {item}'. {state} should link to 'COMMANDS', {item} should link to 'ITEMS'

Save and build the skill. At the '**Endpoint**' Menu point choose **AWS Lambda ARN** and take a note at **Your Skill ID**.

# 3. Create Lambda skill


* On this website [Lambda Functions webpage](https://eu-west-1.console.aws.amazon.com/lambda/home?region=eu-west-1#/functions) click on the _'Create function'_ button.
* Select _'Blueprints'_ from the options
* Search for 'alexa' below, choose 'alexa-skills-kit-color-expert-python' and click on configure.
* Name your function, _'choose and existing role'_ as a Role, then choose _'lambda_basic_execution'_ from the existing roles.
* Skill ID verification should be enabled, paste the **Skill ID** here what you got from Alexa Skills Kit from instructions number 2.
* Copy the Source Code from imirror_lambda.py file to the 'Lambda Function Code' Section, overwrite everything what is in there.
* Click Confirm, and on the right top of the next page there is a string called ARN - take a note of it.

# 4. Link the function and the skill together
* Go back to Alexa Skills kit, and at the '**Endpoint**' Menu point choose **AWS Lambda ARN** and paste the ARN ID to the 'Default Region' section
* Save and build, now the skill and the code are linked and you can start testing it.




