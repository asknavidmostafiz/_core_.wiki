### dequeueReusableCell
##### Call this method only from the tableView(_:cellForRowAt:) method of your table view data source object. This method returns an existing cell of the specified type, if one is available, or it creates and returns a new cell using the class or storyboard you provided earlier. 
Parameters
identifier
A string identifying the cell object to be reused. This parameter must not be nil.

indexPath
The index path specifying the location of the cell. Always specify the index path provided to you by your data source object. This method uses the index path to perform additional configuration based on the cell’s position in the table view.

Return Value
A UITableViewCell object with the associated identifier or nil if no such object exists in the reusable-cell queue.

``` swift
func dequeueReusableCell(withIdentifier identifier: String, for indexPath: IndexPath) -> UITableViewCell
```