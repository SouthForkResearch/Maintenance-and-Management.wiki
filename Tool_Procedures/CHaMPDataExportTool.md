<h2>Run CHaMP Data Export Tool (aka Harold)</h2>

<p>This tool takes the expected feature classes from a CHaMP Survey Geodatabase and exports them to shapefiles. It also takes all expected rasters and exports them to .tif files. It will only include feature classes and rasters that are produced by the CHaMP Topographic Toolbar.  Items with unrecognizable names or are copies (e.g. "1" or "2" or "3", etc at the end) wil not be exported.</p>

1. [Download Tool](https://bitbucket.org/KellyWhitehead/champ-survey-data-export-tool/wiki/browse/)
2. Create the following folders in the root of the C:  C:\Visit_DataForHarold, C:\SurveyDataExportFiles
2. Process the data one year at a time.
3. Copy the year folder to run to a Visit_DataForHarold folder.
4. In the Windows Start Menu Type: <strong>cmd</strong> to open a command window.
5. Type or copy from another source the path to the tool. 

`C:\Tools\CHaMP_Survey_Data_Export_Tool\BatchExport.py C:\Visit_DataForHarold C:\SurveyDataExportFiles\CHaMP C:\SurveyDataExportFiles\BatchLog.txt C:\VisitRunLists\DET_CHaMP_AL_yyyymmdd.csv`

 
_Tool path:_  C:\Tools\CHaMP_Survey_Data_Export_Tool\BatchExport.py  
_Input Data folder:_  C:\Visit_DataForHarold  
_Output folder:_  C:\SurveyDataExportFiles\CHaMP\  
_Batch Log file path:_ C:\SurveyDataExportFiles\BatchLog.txt  
_List of Visits to run:_  D:\VisitRunLists\DET_CHaMP_AL_yyyymmdd.csv  
			
5. Hit Enter
	
6. The data will be located in the \year\watershed\site name\Visit_xxxx\Topo\GISLayers\ 
	
7. Load data to AWS
- Double Click on the CHaMP_Upload_SurveyExport.bat file
- The script will show a prompt when it is finished.
	
