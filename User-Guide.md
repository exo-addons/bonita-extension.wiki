# Start
Launch $EXO_HOME/start_eXo.sh
When server is started, go on http://localhost:8080/portal

Create the first user with informations you want. We will name him James. Just set "password" as password for root (this is used in the sample workflow).

# Sample Workflow Usage

## CraUpload 1.0
On Homepage, you can see the ProcessList Gadget. Click on the link, fill the form, attach a file, and save. Go in File explorer, drive "Collaboration". A new fodler "Documents" was created with subfolder in function of what you enter in the form.

## CraUpload 2.0
To use V2 of the workflow, you will need a second actor. In eXo, create a second user, for example Mary, and log with this account. 
Then, with John, in Bonita, edit James, the first user, to set his manager. Set Mary for this.
In eXo, with James, create a new space names "Consulting Space". Then in ProcessList Gadget, click on the process link. Fill the form, attach a file, and save. Then, Mary have a new task to do : validation. Click on the link, validate the document. The document is uploaded in Consulting Space documents folder. With John, you can see an activity in the stream of this space.
