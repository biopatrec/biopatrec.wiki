# Adding Artifacts

With this option, artifacts can be inserted into the trimmed EMG data in the pre-processing step. If the "Add Artifact" is selected, the following input dialog will be displayed:

![](/biopatrec/biopatrec/blob/wiki/img/AddArtifact.PNG)

**Mean time gap [s]:** 
If only 1 number is set, the artifacts are randomly inserted throughout all thress data sets (training, validation and testing). Input of the time intervalls in the following form: "t_tr, t_v, t_z" yields insertation of the artifacts with time gaps in the trData, vData and tData sets accordingly to three different time intervalls. If a time intervall is set to 0 no artifacts are included in the accoring Data sets.

After the parameters have been set, the user is asked to choose an MATLAB struct (artifact database). If no file is selected, a default DB is used (\SigTreatment\Motion Filters\databases\default_artDB.mat). Creating an artifact database, can be done in the "GUI_Recordings" via _Select artifact to DB_ (Tools Menu).