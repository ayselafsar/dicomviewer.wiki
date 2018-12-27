### Overview
The DICOM Viewer allows the user to display and manipulate DICOM images with a streamlined sidebar and viewer, all without leaving Nextcloud. Once the DICOM Viewer application is enabled in Nextcloud, the app immediately and automatically matches all DICOM files with the *.dcm extension and the application/dicom MIME type. For more information, refer to [here](https://nextcloud.com/blog/digital-imaging-for-medicine-in-nextcloud/)

### Installation
On your Nextcloud, simply navigate to Apps > Multimedia > DICOM Viewer, and enable it.

### Launch DICOM Viewer with single DICOM file
Locate a single DICOM file with *.dcm extension. Then, click on it as seen in the screenshot below.

<kbd>![Open DICOM File](https://github.com/ayselafsar/dicomviewer/blob/master/screenshots/open-dicom-file.png)</kbd>

DICOM Viewer will load only the selected DICOM image.

### Launch DICOM Viewer with multiple DICOM files
Locate a folder containing DICOM files with *.dcm extension or no extension. Then, click the file actions menu and select "Open with DICOM Viewer" option as seen in the screenshot below.

<kbd>![Open DICOM Folder](https://github.com/ayselafsar/dicomviewer/blob/master/screenshots/open-dicom-folder.png)</kbd>

DICOM Viewer will load all DICOM images grouped by study and series in the selected folder and its sub folders, so you can select a study and series in the series panel, then scroll through DICOM images.
