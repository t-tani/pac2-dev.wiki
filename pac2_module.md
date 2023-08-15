# pac2 module

The pac2 module lets users generate the flows they wish to run in PowerAutomate using Python code. This enables the creation of any desired flow without utilizing PowerAutomate's GUI.

## Creating a Flow with the pac2 Module

In this section, we will detail the process of creating a JSON file that can be imported using PowerAutomate Management's flow creation functionality.


### 1. Import Necessary Libraries (pip package is not yet supported)

This assumes that `pac2/{flow,actions,triggers}` is in the current directory.

```py
from flow import *
from triggers import *
from actions import *
```

### 2. Instantiate a Flow

Create an instance to manage the flow.

```py
flow = Flow()
```

### 3. (If the next flow you wish to create requires a connector) Set up the Connector Information

This is primarily required for CreateFlowAction.

```py
connections = Connectors()
connections.add_connection("shared-flowmanagemen-282bc0cf-2475-4655-8262-a6938ff6b179")
```

### 4. Set up the Trigger to Initiate the Flow

In the example below, a scheduled trigger is set up to execute once every day.

```py
trigger = RecurrenceTrigger("reccurence")
trigger.set_schedule("Day", 1)
flow.set_trigger(trigger)  # Setting the Trigger to the Flow
```

### 5. Assign Desired Actions to the Flow

To set an action for the flow, choose one of the methods below:

- `flow.append_action(<Action Instance>)`: Assigns the action after the previously set action. If no action has been set in the Flow, this becomes the initial action.

```py
flow.append_action(InitVariableAction("InitPayloadStr", "payload", "string"))
```

- `flow.add_top_action(<Action Instance>)`: Configures the action to run immediately after the trigger. If an action is already set to execute after the trigger, the new action will run in parallel.

```py
flow.add_top_action(WaitAction("wait02", 1, "Minute"))
```
- `flow.append_action(<Action Instance>, <Action Instance Alreaty Submitted)`: Sets an action to execute after a specified action.

```py
action1 = InitVariableAction("InitPayloadStr", "payload", "string")
action2 = HttpAction("GetPayload1", "https://example.com/pl1.json", "GET")
action3 = HttpAction("GetPayload2", "https://example.com/pl2.json", "GET")

flow.append(action1)
flow.append(action2)
flow.append(action3, action1)  # After executing action1, action2 and action3 run in parallel.
```

### 6. Export the Flow as JSON

```py
flow.export_json() 
```

## Supported Actions

Currently, the pac2 module supports the following Triggers and Actions.

### Triggers

- `ManualTrigger`: Start the flow manually
- `RecurrenceTrigger`: Schedule the start of the flow

### Actions

- HTTP
    - `HTTPAction`: Send HTTP(S) request (requires a premium license)
- Statements
    - `IfStatement`: If statement feature
    - `Foreach`: Apply to each feature
    - `Scope`: Scope feature (used as try, except and finaly）
- Time
    - `AddToTimeAction`: Add to time information
    - `WaitAction`: Wait for a specified time
- Variable
    - `InitVariableActon`: Initialize variables
    - `SetVariableAction`: Assign values to variables
    - `AppendStringToVariableAction`: Add string to variables
    - `IncrementVariable`: Add integer variables
    - `DecrymentVariable`: Subtract integer variables
- FlowManagement
    - `CreateFlowAction`: Generate a new flow from a JSON stored as String variables
    - `DeleteFlowAction`: Delete the flow itself
    - `ListConnectionAction`: Enum connections that the victim user owns
- Teams
    - `GetAllTeamsAction`: Obtain the list of teams in MS Teams that the victim user belongs to
    - `GetChannelsForGroupAction`: Obtain the list of channels in the victim user's teams
    - `GetMessagesFromChannelAction`: Obtain the messages in the Teams channels
- SharePoint
    - `SharepointCopyFileAsyncAction`
    - `SharepointGetFileItemAction`
    - `SharepointGetItemChangesAction`
    - `SharepointGrantAccessAction`
    - `SharepointMoveFileAsyncAction`
    - `SharepointCreateFileAction`
    - `SharepointCopyFolderAsyncAction`
    - `SharepointMoveFolderAsyncAction`
    - `SharepointListFolderAction`
    - `SharepointCreateNewFolderAction`
    - `SharepointGetFileContentByPathAction`
    - `SharepointGetFileMetadataByPathAction`
    - `SharepointGetFileContentAction`
    - `SharepointGetFileMetadataAction`
    - `SharepointUpdateFileAction`
    - `SharepointDeleteFileAction`
    - `SharepointGetFolderMetadataAction`
    - `SharepointGetTablesAction`
    - `SharepointListRootFolderAction`
    - `SharepointExtractFolderV2Action`
- Dropbox
    - `CreateFileAction`: Create files
    - `GetFileContentAction`: Get files from Dropbox
    - `UpdateFileAction`: Upload files to Dropbox
    - `ListFilesInFolderAction`: Enum files in a specified directory
    - `ListFilesInRootFolderAction`: Enum files in a top directory
    - `CopyFileAction`: Copy files
    - `DeleteFileAction`: Delete files
    - `GetFileMetadataAction`: Get metadata of specified files
    - `ExtractArchiveToFolderAction`: Unpack archive files
    - `GetFileContentUsingPathAction`: Get a file from a specified path
    - `GetFileMetadataUsingPathAction`: Get metadata of files from a specified path


