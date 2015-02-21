Welcome to the Team1 wiki!

`Install and Setup Steps:`

`Download and Install`
	`Eclipse`
		`https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/luna/SR1a/eclipse-java-luna-SR1a-win32-x86_64.zip&mirror_id=518`
	`Java SDK`
		`http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html`
	`MongoDB`
		`https://www.mongodb.org/downloads`

`Download repo from Git`
	`https://github.com/Opportunity-Hack-San-Jose-2014/Team1`

`Create new data directory C:\MongoData`
`Command Prompt`
	`Go to Mongo bin path`
	`mongod.exe --dbpath C:\MongoData`

`Command Prompt`
	`Go to Mongo bin path`
	`mongoimport.exe -d ohack2014 -c items C:\Users\sjpl\Desktop\Team1-master\resources\item_details_collection.json`
	`mongoimport.exe -d ohack2014 -c colls C:\Users\sjpl\Desktop\Team1-master\resources\collections_images.json`

`Create a new workspace in Eclipse, then Import from Team1`
	`File -> New -> Project`
		`Java Project`
		`Project Name -> SJPL`
		`File -> Import -> General -> Existing Projects Into Workspace`
			`Team1 Folder`
				`Uncheck:`
					`Team1\ohack2014`
					`Team1\Servers`
	`Add Apache Tomcat - http://stackoverflow.com/questions/25250835/how-to-add-apache-tomcat-7-in-eclipse-luna`
		`Go to Help/Install new Software`
		`Choose "Luna - http://download.eclipse.org/releases/luna"`
		`You will see "Web, Xml, Java EE and OSGi Enterprise Development" Install this Software.`
		`Restart Eclipse`
		`Go to Window/Preferences/Server/Runtime Enviroments and click "add" (Eclipse -> Preferences on Mac)`
			`Apache / Apache Tomcat v7.0`
			`Next -> Download and Install -> Make a new folder`

	`Right Click on ohack2014 project in Package Explorer -> Properties`
		`Java Build Path -> Libraries -> Choose JRE System Library -> Remove`
		`Add Library -> JRE System Library -> Workspace default`

	`Run -> Run on Server`

	`Test http://localhost:8080/ohack2014/spendaday/v1/item/1`


`Download and Install`
	`Node.js`
		`http://nodejs.org/download/`
`Command Prompt`
	`C:\Users\sjpl\Desktop\Team1-master\webapp>npm install`
	`node.exe server.js`
	
`Visit http://localhost:3000`