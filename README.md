# TEN14 Sim skills: files

Files for the skills that come with the TEN14 Sim connector (https://mcp.ten14.ai). A skill whose setup
step puts files on disk, such as Hi 3D and the recreate skills, downloads them from here.

`bundles/<skill>/<sha256>.zip` holds one release of a skill's files, named by the zip's sha256. Don't
pick one by hand: the connector's `get_skill_files` tool says which zip goes with the skills it serves,
and its sha256 to check.
