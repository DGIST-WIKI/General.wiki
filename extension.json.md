# extension.json 의 기능 : setup

extension.json은 익스텐션의 setup을 담당한다.
위키 익스텐션의 변수들을 잘 정리해놓은 텍스트 파일임.

extension.json이 포함하는 정보들은,
익스텐션이 사용한 media handler, parser function, special page, variables...
익스텐션이 사용한 설정 변수들
익스텐션이 사용한 class
익스텐션이 사용한 hook
익스텐션이 사용한 sql database table
익스텐션이 사용한 Localisation 정보 ( i18n )


# 예시 : SyntaxHighlight_GeShi 의 extension.json 파일

    {
	"name": "SyntaxHighlight",
	"version": "2.0",
	"author": [
		"Brion Vibber",
		"Tim Starling",
		"Rob Church",
		"Niklas Laxström",
		"Ori Livneh",
		"Ed Sanders"
	],
	"url": "https://www.mediawiki.org/wiki/Extension:SyntaxHighlight_GeSHi",
	"descriptionmsg": "syntaxhighlight-desc",
	"license-name": "GPL-2.0+",
	"type": "parserhook",
	"require": {
		"MediaWiki": ">= 1.27"
	},
	"MessagesDirs": {
		"SyntaxHighlight_GeSHi": [
			"i18n"
		]
	},
	"AutoloadClasses": {
		"SyntaxHighlight_GeSHi": "SyntaxHighlight_GeSHi.class.php",
		"GeSHi": "SyntaxHighlight_GeSHi.compat.php",
		"ResourceLoaderGeSHiVisualEditorModule": "ResourceLoaderGeSHiVisualEditorModule.php"
	},
	"ExtensionFunctions": [
		"SyntaxHighlight_GeSHi::onSetup"
	],
	"ResourceFileModulePaths": {
		"localBasePath": "modules",
		"remoteExtPath": "SyntaxHighlight_GeSHi/modules"
	},
	"ResourceModules": {
		"ext.pygments": {
			"position": "top",
			"targets": [
				"desktop",
				"mobile"
			],
			"styles": [
				"pygments.generated.css",
				"pygments.wrapper.css"
			]
		},
		"ext.geshi.visualEditor": {
			"class": "ResourceLoaderGeSHiVisualEditorModule",
			"scripts": [
				"ve-syntaxhighlight/ve.dm.MWSyntaxHighlightNode.js",
				"ve-syntaxhighlight/ve.ce.MWSyntaxHighlightNode.js",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightWindow.js",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightDialog.js",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightDialogTool.js",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightInspector.js",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightInspectorTool.js"
			],
			"styles": [
				"ve-syntaxhighlight/ve.ce.MWSyntaxHighlightNode.css",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightDialog.css",
				"ve-syntaxhighlight/ve.ui.MWSyntaxHighlightInspector.css"
			],
			"dependencies": [
				"ext.visualEditor.mwcore"
			],
			"messages": [
				"syntaxhighlight-visualeditor-mwsyntaxhighlightinspector-code",
				"syntaxhighlight-visualeditor-mwsyntaxhighlightinspector-language",
				"syntaxhighlight-visualeditor-mwsyntaxhighlightinspector-none",
				"syntaxhighlight-visualeditor-mwsyntaxhighlightinspector-showlines",
				"syntaxhighlight-visualeditor-mwsyntaxhighlightinspector-title"
			],
			"targets": [ "desktop", "mobile" ]
		}
	},
	"Hooks": {
		"ParserFirstCallInit": [
			"SyntaxHighlight_GeSHi::onParserFirstCallInit"
		],
		"ContentGetParserOutput": [
			"SyntaxHighlight_GeSHi::onContentGetParserOutput"
		],
		"ApiFormatHighlight": [
			"SyntaxHighlight_GeSHi::onApiFormatHighlight"
		],
		"RejectParserCacheValue": [
			"SyntaxHighlight_GeSHi::onRejectParserCacheValue"
		]
	},
	"SyntaxHighlightModels": {
		"css": "css",
		"javascript": "javascript"
	},
	"VisualEditorPluginModules": [
		"ext.geshi.visualEditor"
	],
	"config": {
		"PygmentizePath": false
	},
	"TrackingCategories": [
		"syntaxhighlight-error-category"
	],
	"ParserTestFiles": [
		"tests/parserTests.txt"
	],
	"load_composer_autoloader": true,
	"manifest_version": 1
    }