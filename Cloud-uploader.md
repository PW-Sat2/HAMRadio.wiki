### Note: to upload data to our servers you need to [[load credentials|Credentials-loading]] into application.

## Cloud upload frames from list

By default, auto-upload is enabled:

![image](https://user-images.githubusercontent.com/6267528/44951347-5f146400-ae62-11e8-923d-aaf61704fa38.png)

It means that every frame visible on frames list is automatically sent to cloud.

It's possible to turn off auto-upload by toggling button:   
![image](https://user-images.githubusercontent.com/6267528/44951357-879c5e00-ae62-11e8-9336-42be2699ae51.png)   
Toggling button again to auto-upload will send all not uploaded frames from the list.

## Frame upload status

* Frame waiting to be uploaded:    
![image](https://user-images.githubusercontent.com/6267528/44989918-c2e87b00-af8f-11e8-8db4-8dc4f1a60029.png)   
* Frame uploaded successfully:   
![image](https://user-images.githubusercontent.com/6267528/44990027-18248c80-af90-11e8-96fd-bb5675910bd1.png)   
* Upload error:   
![image](https://user-images.githubusercontent.com/6267528/44990126-5457ed00-af90-11e8-8323-ded0de0bba8f.png)   
    
### Exiting with not completed uploads

If a list contains frames that have not been uploaded to cloud, the application will show a popup at exit:   
![image](https://user-images.githubusercontent.com/6267528/44995412-35168b00-afa3-11e8-8d55-27dd0e3aaf59.png)


## See uploaded frames in cloud service

Each successfully uploaded frame has blue cloud icon and `UUID` identifier. Your can click either on cloud icon or `UUID` label to see frame on http://radio.pw-sat.pl server. Frames labeled as "Telemetry" (green label) are parsed on server side:

![image](https://user-images.githubusercontent.com/6267528/44990791-7bafb980-af92-11e8-8dca-cf20c5663369.png)


## Upload errors

* Check if http://radio.pw-sat.pl/ site is available. If not - your received frames are always automatically stored in `.frames` file, you can [[load the file|Received-frames-list-and-".frames"-files#loading-saved-frames-file]] and upload it when service/internet connection is available.
* If errors occurred check status of your [[credentials (if authentication on server is successful)|Credentials-loading]]. In case of problem re-generate & download new credentials and load them again.

* Frames with upload errors are not re-uploaded automatically - you have to manually push button "Re-upload failed". It will upload on frames with upload errors.   
![image](https://user-images.githubusercontent.com/6267528/44990593-cc72e280-af91-11e8-874d-eaed29f6fec8.png)



