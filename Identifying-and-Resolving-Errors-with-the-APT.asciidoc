Errors reported to the APT Help Desk and potential solutions...

 • Error 1:   

 ############################################      ###################################     
 # --- National Map EPQS Server Offline --- #  OR  # --- NED EPQS Server Offline --- #
 ############################################      ###################################

 •• Answer 1: 

The APT needs the elevation data from that service to ensure that it is selecting the most appropriate primary and secondary weather stations for the analysis. This service is operated and maintained by USGS. Generally, services are back online within 24 hours. Users can check the status of the service here: https://stats.uptimerobot.com/gxzRZFARLZ/793824472. 

Close the APT and retry after the USGS services are back online. 


‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

 • Error 2:   

#######################################################################################################################
#### ------------------------------------------- SINGLE POINT ANALYSIS ------------------------------------------- ####
#######################################################################################################################
Running: ['PRCP', '45.340989', '-122.796384', 2025, '01', '13', None, None,
  'C:\\Users\\<user>\\Documents\\Antecedent Precipitation Tool\\Outputs', '0']
Querying Elevation at Observation Point (45.340989, -122.796384)...
Request URL: https://epqs.nationalmap.gov/v1/json?x=-122.796384&y=45.340989&wkid=4326&units=Feet&includeDate=false
-------------------------------
Elevation = 196.77157794039107 Feet
-------------------------------
Saving complete gridded precipitation time series to CSV in output folder...
Entire TimeSeries rows = 11457
FinalDF rows = 11457
Current year rows = 89
Converting PRCP values to inches...
self.finalDF conversion complete.
Calculating 30-day rolling totals...
Collecting all rolling totals for each day of the year...
Calculating Normal High and Normal Low values for each day of the year...
Evaluating sample points...

	Traceback (most recent call last):
	  File "pandas\_libs\index.pyx", line 548, in pandas._libs.index.DatetimeEngine.get_loc
	  File "pandas\_libs\hashtable_class_helper.pxi", line 2263, in pandas._libs.hashtable.Int64HashTable.get_item
	  File "pandas\_libs\hashtable_class_helper.pxi", line 2273, in pandas._libs.hashtable.Int64HashTable.get_item
	KeyError: 1736726400000000000
	During handling of the above exception, another exception occurred:
	Traceback (most recent call last):
	  File "pandas\core\indexes\base.py", line 3802, in get_loc
	  File "pandas\_libs\index.pyx", line 516, in pandas._libs.index.DatetimeEngine.get_loc
	  File "pandas\_libs\index.pyx", line 550, in pandas._libs.index.DatetimeEngine.get_loc
	KeyError: Timestamp('2025-01-13 00:00:00')
	The above exception was the direct cause of the following exception:
	Traceback (most recent call last):
	  File "pandas\core\indexes\datetimes.py", line 736, in get_loc
	  File "pandas\core\indexes\base.py", line 3804, in get_loc
	KeyError: Timestamp('2025-01-13 00:00:00')
	The above exception was the direct cause of the following exception:
	Traceback (most recent call last):
	  File "arc\anteProcess.py", line 1366, in createFinalDF
	  File "pandas\core\indexing.py", line 1073, in __getitem__
	  File "pandas\core\indexing.py", line 1312, in _getitem_axis
	  File "pandas\core\indexing.py", line 1260, in _get_label
	  File "pandas\core\generic.py", line 4056, in xs
	  File "pandas\core\indexes\datetimes.py", line 738, in get_loc
	KeyError: '2025-01-13'
	Determining relationship between sample points and the normal range...

 •• Answer 2: 
 
Best course of action is to restart the apt and retry analysis. If the error continues, download a fresh copy of the APT, reinstall, and try the analysis again.  Download: https://github.com/erdc/Antecedent-Precipitation-Tool/releases/

Should the APT continue to fail please contact apt-report-issue@usace.army.mil  
 

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

 • Error 3: 

#######################################################################################################################
#### ----------------------------------------- NOAA Server Status Check ------------------------------------------ ####
#######################################################################################################################
Server Base URL = https://www1.ncdc.noaa.gov/pub/data/ghcn/daily
Testing if NOAA's Server is currently accessible...
  Attempting to download: https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
NOAA'S HTTP SERVER IS UNAVAILABLE - ATTEMPTING TO USE FTP SERVER AS A WORKAROUND...
Server Base URL = ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily
Testing if NOAA's Server is currently accessible...
  Attempting to download: ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
  Attempt 2 of 5 - Downloading: ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
   -Creating FTP Instance for ftp.ncdc.noaa.gov...
  Attempt 3 of 5 - Downloading: ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
   -Creating FTP Instance for ftp.ncdc.noaa.gov...
  Attempt 4 of 5 - Downloading: ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
   -Creating FTP Instance for ftp.ncdc.noaa.gov...
  Attempt 5 of 5 - Downloading: ftp://ftp.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
   -Creating FTP Instance for ftp.ncdc.noaa.gov...
                   ###################
  NOAA's Server is ###---OFFLINE---###
                   ###################
  Request terminated, as weather data is currently inaccessbile.

 •• Answer 3: 
 
This error is most likely caused by one of two problems. Either there is a network error or configuration that is preventing the APT from reaching ftp://ftp.ncdc.noaa.gov in which case the problem will need to be solved by the system administrator on the network in question, as the APT has no ability to override the network settings of its host environment. The second potential cause of this issue could be that NOAA's server is legitimately down. The best way to differentiate between the two problems would be to attempt to run the APT on other machines and with other networks.

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

 • Error 4:

#--------------------------------------- PDSI - Palmer Drought Severity Index ---------------------------------------#
Querying the Palmer Drought Severity Index...
  Checking for this month's PDSI file on local drive...
    This month's PDSI file not found on local drive
  Querying the name and date of the latest PDSI file...
    Latest file = climdiv-pdsidv-v1.0.0-<html>
  Checking for PDSI file on local drive...
    Local PDSI file not found.
  Connecting to latest PDSI file on server...
      #---PDSI Not Available---#
Traceback (most recent call last):
  File "urllib3\connectionpool.py", line 703, in urlopen
  File "urllib3\connectionpool.py", line 386, in _make_request
  File "urllib3\connectionpool.py", line 1042, in _validate_conn
  File "urllib3\connection.py", line 467, in connect
  File "urllib3\connection.py", line 540, in _match_hostname
  File "urllib3\util\ssl_match_hostname.py", line 150, in match_hostname
urllib3.util.ssl_match_hostname.CertificateError: hostname 'www1.ncdc.noaa.gov' doesn't match either of
  'data.noaa.gov', 'ncdc.noaa.gov', 'ncei.noaa.gov', 'www.ncdc.noaa.gov', 'www.ncei.noaa.gov'
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
  File "requests\adapters.py", line 489, in send
  File "urllib3\connectionpool.py", line 787, in urlopen
  File "urllib3\util\retry.py", line 592, in increment
urllib3.exceptions.MaxRetryError: HTTPSConnectionPool(host='www1.ncdc.noaa.gov', port=443): Max retries exceeded with
  url: /pub/data/cirs/climdiv/climdiv-pdsidv-v1.0.0-%3Chtml%3E (Caused by SSLError(CertificateError("hostname
  'www1.ncdc.noaa.gov' doesn't match either of 'data.noaa.gov', 'ncdc.noaa.gov', 'ncei.noaa.gov', 'www.ncdc.noaa.gov',
  'www.ncei.noaa.gov'")))
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
  File "arc\query_climdiv.py", line 223, in get_pdsidv
  File "arc\query_climdiv.py", line 172, in ensure_current_pdsidv_file
  File "requests\api.py", line 73, in get
  File "requests\api.py", line 59, in request
  File "requests\sessions.py", line 587, in request
  File "requests\sessions.py", line 701, in send
  File "requests\adapters.py", line 563, in send
requests.exceptions.SSLError: HTTPSConnectionPool(host='www1.ncdc.noaa.gov', port=443): Max retries exceeded with url:
  /pub/data/cirs/climdiv/climdiv-pdsidv-v1.0.0-%3Chtml%3E (Caused by SSLError(CertificateError("hostname
  'www1.ncdc.noaa.gov' doesn't match either of 'data.noaa.gov', 'ncdc.noaa.gov', 'ncei.noaa.gov', 'www.ncdc.noaa.gov',
  'www.ncei.noaa.gov'")))
      #---PDSI Not Available---#
-----------------------------------------------------------------------------------------------------------------------

 •• Answer 4: 
 
This is most likely caused by an issue with the configuration of the host computer's network. The best thing to do here would be make sure everything is up to date and reinstall the APT. Should that fail contact local system administrators to look into why the APT is failing to connect to the public internet.
 
‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

 • Error 5:

#---------------------------------------------- MULTIPROCESSING FINISH ----------------------------------------------#
Waiting for sub-processes to download stations:
All jobs complete.  Killing sub-processes...
Waiting for sub-processes to close...
All sub-processes dead and accounted for.
-----------------------------------------------------------------------------------------------------------------------

Attempting to pickle Station Records for future use within 12 hours...
Searching for primary station...
No suitable primary station locations were found by the APT...

Searching for primary station...
No suitable primary station locations were found by the APT...

Searching for primary station...
No suitable primary station locations were found by the APT...

Searching for primary station...
No suitable primary station locations were found by the APT...

 •• Answer 5: 
 
 The APT could not find enough data to run. Run the APT in gridded mode in regions with sparse data.

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

 • Error 6:

#######################################################################################################################
#### --------------------------------- Single Point Batch Analysis - Date 1 of 3 --------------------------------- ####
#######################################################################################################################

Running: ['PRCP', '37.753415', '-88.649959', 2024, '11', '24', None, None,
  'C:*****directory****\\Antecedent.Precipitation.Tool\\Antecedent Precipitation Tool\\Outputs',
  '0']

Querying Elevation at Observation Point (37.753415, -88.649959)...
Request URL: https://epqs.nationalmap.gov/v1/json?x=-88.649959&y=37.753415&wkid=4326&units=Feet&includeDate=false
-------------------------------.
Elevation = 472.1652705193931 Feet
-------------------------------
Creating stationData output directory (C:*****directory****
  Precipitation Tool\Outputs\v2_0_0\37.753415, -88.649959\Station Data)...
Getting complete PRCP history for (37.753415, -88.649959)...
Creating complete list of coordinates...
Locating closest coordinate pair...
Downloading gridded time series data...

Error:curl error: Server returned nothing (no headers, no data)
curl error details:
Warning:oc_open: Could not read url
Error:curl error: Server returned nothing (no headers, no data)
curl error details:
Warning:oc_open: Could not read url
The APT cannot complete this analysis.

The following error occurred. Please close the APT and reboot.

Exception in Tkinter callback
multiprocessing.pool.RemoteTraceback:
"""
Traceback (most recent call last):
  File "multiprocessing\pool.py", line 125, in worker
  File "multiprocessing\pool.py", line 48, in mapstar
  File "arc\netcdf_parse_all.py", line 265, in nc_file_worker
  File "src\netCDF4\_netCDF4.pyx", line 4973, in netCDF4._netCDF4.Variable.__getitem__
  File "src\netCDF4\_netCDF4.pyx", line 5930, in netCDF4._netCDF4.Variable._get
  File "src\netCDF4\_netCDF4.pyx", line 2028, in netCDF4._netCDF4._ensure_nc_success
RuntimeError: NetCDF: I/O failure
"""

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "tkinter\__init__.py", line 1892, in __call__
  File "arc\ant_GUI.py", line 790, in calculate_and_graph
  File "arc\ant_GUI.py", line 919, in get_inputs_range
  File "arc\ant_GUI.py", line 1471, in calculate_or_add_batch
  File "arc\anteProcess.py", line 593, in setInputs
  File "arc\anteProcess.py", line 1238, in createFinalDF
  File "arc\netcdf_parse_all.py", line 371, in __call__
  File "multiprocessing\pool.py", line 364, in map
  File "multiprocessing\pool.py", line 771, in get
RuntimeError: NetCDF: I/O failure
Microsoft Outlook not found on this machine. Cannot create message automatically.
 -Opening error log for user to transmit manually...

 •• Answer 6: 
 
Best course of action is to restart the apt and retry analysis. If the error continues, download a fresh copy of the APT, reinstall, and try the analysis again.  Download: https://github.com/erdc/Antecedent-Precipitation-Tool/releases/

Should the APT continue to fail please contact apt-report-issue@usace.army.mil  

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵
 
 
  • Error 7:
  
No suitable station available to replace null values.

Attempting linear interpolation to fill null values...
82 null values remaining.
Unfortunately, data gaps still persist after interpolating. Therefore, the APT was unable to complete your analysis.
-----------------------------------------------------------------------------------------------------------------------

Null values remain after interpolation... the APT cannot complete this analysis


 •• Answer 7: 
 
 The APT could not find enough data to run. Run the APT in gridded mode in regions with sparse data.

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵


  • Error 8:
  
#######################################################################################################################
#### ----------------------------------------- NOAA Server Status Check ------------------------------------------ ####
#######################################################################################################################
Server Base URL = https://www1.ncdc.noaa.gov/pub/data/ghcn/daily
Testing if NOAA's Server is currently accessible...
  Attempting to download: https://www1.ncdc.noaa.gov/pub/data/ghcn/daily/readme.txt
  NOAA's Servers ONLINE.  Proceeding with request...
-----------------------------------------------------------------------------------------------------------------------


#######################################################################################################################
#### -------------------------------------- Analyzing NOAA Gridded Dataset --------------------------------------- ####
#######################################################################################################################

#######################################################################################################################
#### -------------------------------------- Analyzing NOAA Gridded Dataset --------------------------------------- ####
#######################################################################################################################

#######################################################################################################################
#### -------------------------------------- Analyzing NOAA Gridded Dataset --------------------------------------- ####
#######################################################################################################################

#######################################################################################################################
#### -------------------------------------- Analyzing NOAA Gridded Dataset --------------------------------------- ####
#######################################################################################################################

#######################################################################################################################
#### -------------------------------------- Analyzing NOAA Gridded Dataset --------------------------------------- ####
#######################################################################################################################

 •• Answer 8:
 
Best course of action is to restart the apt and retry analysis. If the error continues, download a fresh copy of the APT, reinstall, and try the analysis again.  Download: https://github.com/erdc/Antecedent-Precipitation-Tool/releases/

Should the APT continue to fail please contact apt-report-issue@usace.army.mil  

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

  • Error 9:
  
No suitable station available to replace null values.

Attempting linear interpolation to fill null values...
88 null values remaining.
Unfortunately, data gaps still persist after interpolating. Therefore, the APT was unable to complete your analysis.
-----------------------------------------------------------------------------------------------------------------------

Null values remain after interpolation... the APT cannot complete this analysis

The APT cannot complete this analysis.

The following error occurred. Please close the APT and reboot.

Exception in Tkinter callback
Traceback (most recent call last):
  File "tkinter\__init__.py", line 1892, in __call__
  File "arc\ant_GUI.py", line 773, in calculate_and_graph
  File "arc\ant_GUI.py", line 841, in get_inputs_unique
  File "arc\ant_GUI.py", line 1352, in calculate_or_add_batch
  File "arc\anteProcess.py", line 593, in setInputs
  File "arc\anteProcess.py", line 1184, in createFinalDF
RuntimeError: No active exception to reraise


 •• Answer 9: 
 
 The APT could not find enough data to run. Run the APT in gridded mode in regions with sparse data.

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵

  • Error 10:
  
#######################################################################################################################
#### ------------------------------------------- SINGLE POINT ANALYSIS ------------------------------------------- ####
#######################################################################################################################
Running: ['PRCP', '39.550723', '-90.385151', 2024, '02', '24', None, None,
  'C:\\Users\\<user>\\Documents\\Antecedent Precipitation Tool\\Outputs', '0']
Querying Elevation at Observation Point (39.550723, -90.385151)...
Request URL: https://epqs.nationalmap.gov/v1/json?x=-90.385151&y=39.550723&wkid=4326&units=Feet&includeDate=false
-------------------------------
Elevation = 655.8113107759875 Feet
-------------------------------
Creating output directory (C:\Users\<user>\Documents\Antecedent Precipitation Tool\Outputs\v2_0_0\39.550723,
  -90.385151)...
Creating stationData output directory (C:\Users\<user>\Documents\Antecedent Precipitation
  Tool\Outputs\v2_0_0\39.550723, -90.385151\Station Data)...
Downloading list of NCDC GHCN daily weather stations...


 •• Answer 10:
 
Best course of action is to restart the apt and retry analysis. If the error continues, download a fresh copy of the APT, reinstall, and try the analysis again.  Download: https://github.com/erdc/Antecedent-Precipitation-Tool/releases/

Should the APT continue to fail please contact apt-report-issue@usace.army.mil  

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵


  • Error 11:
  
#######################################################################################################################
#### ----------------------------- HUC12 WATERSHED ANALYSIS - SAMPLING POINT 1 of 3 ------------------------------ ####
#######################################################################################################################

Running: ['PRCP', 35.885555, -88.747452, 2024, '10', '08', None, None,
  'C:\\Users\\<user>\\Desktop\\Antecedent.Precipitation.Tool\\Antecedent Precipitation Tool\\Outputs', '0']

Querying Elevation at Observation Point (35.885555, -88.747452)...
Request URL: https://epqs.nationalmap.gov/v1/json?x=-88.747452&y=35.885555&wkid=4326&units=Feet&includeDate=false
-------------------------------
Elevation = 436.7594721029431 Feet
-------------------------------
Creating output directory (C:\Users\<user>\Desktop\Antecedent.Precipitation.Tool\Antecedent Precipitation
  Tool\Outputs\v2_0_0\35.885555, -88.747452)...
Creating stationData output directory (C:\Users\<user>\Desktop\Antecedent.Precipitation.Tool\Antecedent Precipitation
  Tool\Outputs\v2_0_0\35.885555, -88.747452\Station Data)...
Downloading list of NCDC GHCN daily weather stations...


 •• Answer 11:
 
Best course of action is to restart the apt and retry analysis. If the error continues, download a fresh copy of the APT, reinstall, and try the analysis again.  Download: https://github.com/erdc/Antecedent-Precipitation-Tool/releases/

Should the APT continue to fail please contact apt-report-issue@usace.army.mil  

‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵‿︵
