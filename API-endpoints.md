*  `/` home

*  `/api/csv-files `// returns all available csv files in ./rawCSVs folder

*   `/api/csvdata/:id`  // given the filename as the param in this request 
returns json data of the csv file name give as the url param

*  `/api/data/local-spread-sheets` // returns all available spreadsheet files in
 the ./rawXlsxs folder
 
*  `/api/data/local-xlsl-file/:id` //given the right name as the param (:id) 
it will return json data of the given file

*  `/api/data/google-spread-sheets` // should list all available spreadsheets 
 to be used with /api/data/google-spread-sheets/:id (where each spreadsheet 
 id should be used with this endpoint)
 
 .`/api/data/google-spread-sheets/:id` // returns data from google drive api 
 services if spreadsheet and id and credentials are well configured (check 
 app dir ./nodejsModule/client_secret.json, client_email: 'Value to share'). 
 This `/api/data/google-spread-sheets` should be the reference to use for
 end point = `/api/data/google-spread-sheets/:id`
To setup your google application to use with this **endpoint refer **[[HERE|Configure-google-drive-services-to-share-spreadsheets-via-their-api]]
 
 see nodejsModule/index.js in root dir for endpoint and maybe helpful comments