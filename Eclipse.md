- Change Maven settings:

Go to the option Windows->Preferences->User Settings

then update the setting.xml file and click "update settings" button

then click "Apply" and then "Apply and close"

- Sample settings.xml

<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">

<localRepository>path of your repository(all the dependencies will store this path)<localRepository>

</settings>

