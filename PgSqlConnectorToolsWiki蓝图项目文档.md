**引入插件并添加依赖项**  
在“项目”中将所需模块添加到 ProjectBuild.cs:
```  
using UnrealBuildTool;
public class PgSqlConnector : ModuleRules
{
	public PgSqlConnector(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PrivateDependencyModuleNames.AddRange(new string[] { "PgSqlConnectorTools" });
		PublicDependencyModuleNames.AddRange(new string[]
			{ "Core", "CoreUObject", "Engine", "InputCore", "EnhancedInput", "PgSqlConnectorTools" });
	}
}
```  
**向项目中添加代码**
``` 
{
	"FileVersion": 3,
	"EngineAssociation": "5.7",
	"Category": "",
	"Description": "",
	"Modules": [
		{
			"Name": "PgSqlConnector",
			"Type": "Runtime",
			"LoadingPhase": "Default"
		}
	],
	"Plugins": [
		{
			"Name": "ModelingToolsEditorMode",
			"Enabled": true,
			"TargetAllowList": [
				"Editor"
			]
		},
		{
			"Name": "PgSqlConnectorTools",
			"Enabled": true
		}
	]
}
```
**初始化MysqlConnectorTools连接**
![Init Connection](https://raw.githubusercontent.com/664235822/PgSqlConnectorExamples/main/Wiki/Init.png)

**插入、更新、删除Sql列表蓝图方法的实现**
![Execute Sql Arrays](https://raw.githubusercontent.com/664235822/PgSqlConnectorExamples/main/Wiki/ExecuteSqlArrays.png)

**查询和查询回调函数方法的实现**
![Query Sql](https://raw.githubusercontent.com/664235822/PgSqlConnectorExamples/main/Wiki/QuerySql.png)

**游戏结束时关闭连接**
![Close Connection](https://raw.githubusercontent.com/664235822/PgSqlConnectorExamples/main/Wiki/Close.png)