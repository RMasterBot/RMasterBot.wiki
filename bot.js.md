# Description
The base of all the bot for managing rate limits, configurations, access tokens.  
It's contains functions to implement if you want to use them.  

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

## Methods
* bool isStandalone()
* string getName()
* void setName(**string** name)
* string getFolder()
* void setFolder(**string** folder)
* string getCurrentConfigurationName()
* void setCurrentConfiguration(**object** configuration)
* object getCurrentConfiguration()
* void setAllConfigurations(**array** configurations)
* array getAllConfigurations()
* void useConfigurationByName(**string** configurationName)
* object getUserAccessTokenFileByUser(**string** user)
* void loadUserAccessTokenByUser(**string** user)
* string getCurrentAccessToken()
* void setCurrentAccessToken(**string** accessToken)
* void enableModels()
* void disableModels()
* void setAccessToken(**object** accessToken)
* string getAccessTokenUrl() -> TO IMPLEMENT
* string extractResponseDataForAccessToken(**object** req) -> TO IMPLEMENT
* void requestAccessToken(**string** responseData, **function** callback) -> TO IMPLEMENT
* bool isUserAccessTokenCompatibleWithCurrentConfiguration(**string** user)
* bool isAccessTokenSetted()
* void download(**string** url, **string** destination, **function** callback, **int** countAttempt)
* int getDefaultRemainingRequest(**string** url)
* int getDefaultRemainingTime(**string** url)
* int getRemainingRequestsFromResult(**object** resultFromRequest) -> TO IMPLEMENT
* void updateRemainingRequests(**object** resultFromRequest, **mixed|undefined,string,array**urls)
* object getCurrentRateLimitFile()
* array getCurrentRateLimit()
* void saveCurrentRateLimit(**array** rateLimits)
* bool hasRemainingRequests()
* bool hasRemainingRequestsFor(**array** urls)
* array countRemainingRequestsFor(**array** urls)
* void loadModels()
* bool isFileExist()
* exception RError(**string** code, **string** message, **mixed** args...)
* int arrayMin(**array** array)
* string getPrivateJobFile(**string** job)
* string getJobFile(**string** job)
* void formatNewAccessToken(**object** accessTokenData, **string** scopes, **function** callback)
* string getAccessTokenFromAccessTokenData(**object** accessTokenData) -> TO IMPLEMENT
* string getTypeAccessTokenFromAccessTokenData(**object** accessTokenData) -> TO IMPLEMENT
* void getUserForNewAccessToken(**object** accessTokenData, **function** callback) -> TO IMPLEMENT
* void saveNewAccessToken(**object** accessTokenData)

## module.exports
Bot