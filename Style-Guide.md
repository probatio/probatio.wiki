This style guide is a work in progress and not yet implemented across the project. You may join the discussion [here](https://github.com/probatio/probatio/issues/11)

## Directory and file names:

- Never use spaces in directory or file names (it makes it easier if we ever need to write a shell script to automate something)

### Option 1 (currently implemented for STLs in probatio/probatio-3dprinting)

- Use underscores as word-separators in filenames
- Use dashes as word-separators in repository names

### Option 2

- Use dashes as word-separators everywhere
- Use underscores to separate semantic fields within a filename, e.g. assembly-name_part-name.stl for STL files.