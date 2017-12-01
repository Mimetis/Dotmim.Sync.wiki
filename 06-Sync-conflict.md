# Conflicts

## Default behavior

By default, conflicts are resolved automaticaly with the Policy property `ConflictResolutionPolicy` set in the `SyncConfiguration` object :  
```
configuration.ConflictResolutionPolicy = ConflictResolutionPolicy.ServerWins;
``` 
You can choose either `ConflictResolutionPolicy.ServerWins` or `ConflictResolutionPolicy.ClientWins` policy.

## Handling conflicts manually

If you decide to manually resolve a conflict, the `ConflictResolutionPolicy` option will be ignored.  
A conflict is allways resolved from the server. 

To be able to resolve a conflict, you just have to subscribe on the `ApplyChangedFailed` event and choose the correct version.  

You will determinate the correct version through the `ApplyAction` object :

* `ConflictAction.ClientWins` : The client row will be applied on server, even if there is a conflict, so the client row wins.
* `ConflictAction.ServerWins` : The client row won't be applied on the server, so the server row wins.

```
        agent.ApplyChangedFailed += ApplyChangedFailed;

        static void ApplyChangedFailed(object sender, ApplyChangeFailedEventArgs e)
        {
            // tables name
            string serverTableName = e.Conflict.RemoteChanges.TableName;
            string clientTableName = e.Conflict.LocalChanges.TableName;

            // server row in conflict
            var dmRowServer = e.Conflict.RemoteChanges.Rows[0];
            var dmRowClient = e.Conflict.LocalChanges.Rows[0];

            // Example 1 : Resolution based on rows values
            if ((int)dmRowServer["ClientID"] == 100 && (int)dmRowClient["ClientId"] == 0)
                e.Action = ApplyAction.Continue;
            else
                e.Action = ApplyAction.RetryWithForceWrite;

            // Example 2 : resolution based on conflict type
            // Line exist on client, not on server, force to create it
            //if (e.Conflict.Type == ConflictType.RemoteInsertLocalNoRow || e.Conflict.Type == ConflictType.RemoteUpdateLocalNoRow)
            //    e.Action = ApplyAction.RetryWithForceWrite;
            //else
            //    e.Action = ApplyAction.Continue;
        }
```