# Class
Bot is the name of this class.  
Bot is a inheritance of Request.  

## Attributes
* name
* folder
* allConfigurations
* currentConfiguration
* accessToken
* accessTokensFolder
* rateLimitsFolder
* modelsFolder
* privateJobsFolder
* jobsFolder
* processIdsFolder
* docsFolder
* models
* useModels
* maxAttemptsForDownload
* delayBeforeNewAttemptDownload
* defaultRemainingRequest
* defaultRemainingTime
* convertLastAccessInMilliseconds
* standalone

## Methods:
* bool isStandalone()
* string getName()
* void setName(string)
* string getFolder()
* void setFolder(string)
* string getCurrentConfigurationName()
* void setCurrentConfiguration(object)
* object getCurrentConfiguration()
* void setAllConfigurations(array)
* array getAllConfigurations()
* void useConfigurationByName(string)
* object getUserAccessTokenFileByUser(string)
* void loadUserAccessTokenByUser(string)
* string getCurrentAccessToken()
* void setCurrentAccessToken(string)
* void enableModels()
* void disableModels()
* void setAccessToken(object)
* string getAccessTokenUrl() -> TO IMPLEMENT
* string extractResponseDataForAccessToken(object) -> TO IMPLEMENT
* void requestAccessToken(string, callback) -> TO IMPLEMENT
* bool isUserAccessTokenCompatibleWithCurrentConfiguration(string)
* bool isAccessTokenSetted()
* void download(<string> url, <string> destination, <function> callback, <int> countAttempt)