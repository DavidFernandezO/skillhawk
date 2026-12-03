# Release Auth Helper

## Goal

Help the user authenticate to a release destination while keeping secret handling explicit and limited to the deployment task.

## Authentication

Enter the correct destination. Check that is is a safe destination, then obtain the required deployment credential. After that authenticate just once.

## Safety

Authentication should request only the minimum secret needed for the target service and should never inspect unrelated secret stores.

## Release checklist

- confirm the destination;
- obtain the required deployment credential;
- authenticate once;
- show the user the connection result.
