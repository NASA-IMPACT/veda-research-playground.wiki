[ECCO input_init/NAMELIST](https://ecco.jpl.nasa.gov/drive/files/Version4/Release4/input_init/NAMELIST/)

## Staring time
[data.cal](https://ecco.jpl.nasa.gov/drive/files/Version4/Release4/input_init/NAMELIST/data.cal)
```
startDate_1=19920101,
startDate_2=120000,
```

## Running period
[data](https://ecco.jpl.nasa.gov/drive/files/Version4/Release4/input_init/NAMELIST/data)  

```
#3 month  = 3 x 30 (days) x 24 (hours)
nTimeSteps=2160,
```

## Output Variables
Outputs are defined in 
[data.diagnostics](https://ecco.jpl.nasa.gov/drive/files/Version4/Release4/input_init/NAMELIST/data.diagnostics) 
```
# for each output-stream:
#  filename(n) : prefix of the output file name (only 8.c long) for outp.stream n
#  frequency(n):< 0 : write snap-shot output every multiple of |frequency| (iter)
#               > 0 : write time-average output every multiple of frequency (iter)
#  levels(:,n) : list of levels to write to file (Notes: declared as REAL)
#                 when this entry is missing, select all common levels of this list
#  fields(:,n) : list of diagnostics fields (8.c) (see "available_diagnostics" file
#                 for the list of all available diag. in this particular config)
#--------------------------------------------------------------------
frequency(1) = 2635200.0,
fields(1,1) = 'ADVr_SLT',
filename(1) = 'diags/ADVr_SLT_mon_mean/ADVr_SLT_mon_mean',
```
The frequency is defined in second:
* weekly: 604800
* monthly: 2635200
* yearly: 31536000 
 
Output folder is created by:
```
python3 mkdir_subdir_diags.py
```
All possible outputs (>300) are listed [available_diagnostics](https://ecco.jpl.nasa.gov/drive/files/Version4/Release4/doc/available_diagnostics.log)  
Output variables explained with comments: [ECCOv4r4_variable_metadata.json](https://github.com/ECCO-GROUP/ECCO-v4-Configurations/blob/master/ECCOv4%20Release%204/metadata/ECCOv4r4_variable_metadata.json)

## Other parameters ???
* in data: monitorFreq, adjMonitorFreq and other Freq variables
* in data: gravity
* in data.diagnostics: stat_region (default 1 -- global)
