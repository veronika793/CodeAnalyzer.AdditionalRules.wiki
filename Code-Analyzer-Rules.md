Welcome to the CodeAnalyzer.AdditionalRules wiki!


# Rules

* Added line length constraint, that can be set from stylecop.json file

# How to install 
* Download from nuget `CodeAnalyzers.AdditionalRules` or run `Install-Package CodeAnalyzers.AdditionalRules -Version 1.0.2`
* Add stylecop.json into the settings of your project
* Add to readabilityRules the new settings: 
`"maximumLineLength": {length allowed}`
![stylecop settings file](https://lh5.googleusercontent.com/w91GNzbAhBZe40K5KaAeJwY_c-n3juoBwAltZw_sakS8V3-QuU7SCH4uesgUp9HFBpodE6tmdxuHxnThjOjw=w1920-h938)

* The rule is set as warning, but can be configured from Dependencies -> Analyzers settings or from StylecopRuleSetFile (Code of the error CR9000)

![Warning image](https://lh5.googleusercontent.com/-ZTB3qbUJsFWNS5tBnsKk9B6v9F4PCDdB3PUms9bb7VbqCaAqb81mzeUUZhgTrbqWQ43rZq_Ze1NdiCuHOuY=w1920-h938)