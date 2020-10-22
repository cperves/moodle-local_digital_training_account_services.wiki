# Installation of Moodle plugins for Panorama board
## Install the required plugins
donload and install in given directory
* [moodle-local_digtal_training_account_services](https://github.com/cperves/moodle-local_digtal_training_account_services)
  * webservice exposition moodle plugin **required**
  * in /moodle_path/local/
* [moodle-logstore_last_updated_course_module](https://github.com/cperves/moodle-logstore_last_updated_course_module)
  * log store moodle plugin **required**
  * in /moodle_path/admin/tool/log/store
* [moodle-logstore_last_viewed_course_module](https://github.com/cperves/moodle-logstore_last_viewed_course_module)
  * log store moodle plugin **required** 
  * in /moodle_path/admin/tool/log/store
* [moodle-local_metadata](https://github.com/cperves/moodle-local_metadata)
  * local metadata [forked](https://github.com/PoetOS/moodle-local_metadata) **required**
  * in /moodle_path/local/
* [moodle-local_metadata_tools](https://github.com/cperves/moodle-local_metadata_tools)
  * local plugin tools for local_metadata **required**
  * in /moodle_path/local/
* [moodle-local_user_identity_checker](https://github.com/cperves/moodle-local_user_identity_checker)
  * local plugin for authorisation agreement only if you have external moodle to connect to from Panorama
  * in /moodle_path/local/

## Launch moodle upgrade
* From moodle web administration
* or with cli moodle command line
```bash
php /moodle_path/admin/cli/upgrade.php
```
## Activate plugins
* From Moodle web administration
* Site administration ->  Plugins ->  Logging ->  Manage log stores
* activate the 2 following plugins
  * last updated course module log store
  * last viewed course module log store

## Plugin Settings
### local metadatas
* Site administration -> Plugins -> Local plugins -> Metadata
* check metadatacontext_module | metadataenabled setting
* uncheck coursemodulehookenabled -> this will prevent metadata settings in the course form edition
* add metadatas
  * With moodle cli command line
```shell script
ssh -A root@mdl35-w1-pprd.di.unistra.fr
sudo -u www-data /usr/bin/php /var/www/unistra/local/metadata_tools/cli/add_metadata_category.php --category=poc --contextlevel=70 --sortorder=0

# keep the returned id for next command 
, the metadata catagory was created and it's it id. local metadata category created with id 1 = previous_categoryid

sudo -u www-data /usr/bin/php /var/www/unistra/local/metadata_tools/cli/add_metadata_field.php --category=previous_categoryid --field="eolepositioning" --dname="Positioning tests" --contextlevel=70 --datatype=checkbox --sortorder=0

sudo -u www-data /usr/bin/php /var/www/unistra/local/metadata_tools/cli/add_metadata_field.php --category=previous_categoryid --field="eoleinstitution" --dname=Institution --contextlevel=70 --datatype=text --sortorder=0

sudo -u www-data /usr/bin/php /var/www/unistra/local/metadata_tools/cli/add_metadata_field.php --category=previous_categoryid --field="eoledomain" --dname=Domain --contextlevel=70 --datatype=menu --sortorder=0 --param1="Mathematics\r\nLiterature\r\nBiology\r\nInformatic\r\nHistory"

sudo -u www-data /usr/bin/php /var/www/unistra/local/metadata_tools/cli/add_metadata_field.php --category=previous_categoryid --field="eolelevel" --dname=Level --contextlevel=70 --datatype=menu --sortorder=0 --param1="L1\r\nL2\r\nL3\r\nM1\r\nM2"

```
  * add default metadatas values
    * From moodle web administration
    * Site administration -> Plugins -> Activity modules -> Module metadata

### local digital training account services
#### Webservices settings
* install all the necessary with moodle cli command line
```bash
sudo -u www-data /usr/bin/php /var/www/unistra/local/digital_training_account_services/cli/install_ws.php
```
* These will create
  * an external webservice
  * a digital_training_account_services_user user with correct role(digital_training_account_services_ws) and all necessary capabilities to run wsdigitaltrainingaccountservice webservice 
* From moodle eb administration generate a token for the created user and the wsdigitaltrainingaccountservice webservice
* keep this _moodle_token_ in mind for Panorama setting
#### Plugin settings
* In moodle web administration
* Site administration -> Plugins -> Local plugins -> local digital training account services
* set local_digital_training_account_services | unloggedasnew : this will considerer all the previous courses and actions as new in the Panorama board
* set local_digital_training_account_services | calendarlimitnumber as 200
  * maximum events returned by moodle
  * if moodle patch MDL-59650 is applied then and only then you can put 0 as unlimited
* let other settings as default
### local user_identity_checker
you'll need this plugin if you have to connect "external moodles" into Panorama application

* External moodles are technically moodles where a given user authentify with a potentially different username since authentication systems are differents
* Then user must confirm is remote external moodle username by connecting to the targetted external moodle and check the confirm checkbox
* This will enable Panorama to get the right and sure username for the external moodle
  
#### Panorama certificate generation
In Panorama administration interface, under config, certificate generation dic is available
```bash
ssh-keygen -t rsa -b 4096 -m PEM -f jwt-panorama-registration.key
# leave password as blank
openssl rsa -in jwt-panorama-registration.key -pubout -outform PEM -out jwt-panorama-registration.key.pub
``` 
With these two generated keys fill in Panorama values under config: 
* DASHBOARD_PUBLIC_KEY 
* DASHBOARD_PRIVATE_KEY 

#### Generate certificate for the targetted external moodle 
To be done for each external moodles
```bash
ssh-keygen -t rsa -b 4096 -m PEM -f jwt-moodle-registration.key
# leave password as blank

openssl rsa -in jwt-panorama-registration.key -pubout -outform PEM -out jwt-moodle-registration.key.pub
```
#### Prepare the connection of an external moodle
From Panorama application administration
* create a new organisation
* create a moodle instance 
  * fill the moodle token with _moodle_token_
  * enter the external moodle public key -> jwt-moodle-registration.key.pub content

#### Add autorised Panorama board in the external moodle
* In moodle web administration
* Site administration -> Plugins -> Local plugins -> user identity checker local plugin -> External dashboards admin -> External dashboards admin
* Add a Panorama  Dashboard
  * url of the dashboard
  * DASHBOARD_PUBLIC_KEY

Panorama and external Moodle will then be able to communicate with JWT sessions.




