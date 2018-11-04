Welcome to the CodeAnalyzer.AdditionalRules wiki!


# Rules

* Added line length constraint, that can be set from stylecop.json file

# How to install 
* Download from nuget `CodeAnalyzers.AdditionalRules` or run `Install-Package CodeAnalyzers.AdditionalRules -Version 1.0.2`
* Add stylecop.json into the settings of your project
* Add to readabilityRules the new settings: 
`{
  "settings": {
    "readabilityRules": {
      "maximumLineLength": 120
	  }
  }
}`
* The rule is set as warning, but can be configured from Dependencies -> Analyzers settings or from StylecopRuleSetFile (Code of the error CR9000)