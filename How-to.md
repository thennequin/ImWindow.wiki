# Clone
Clone the project including submodules

`git clone --recursive https://github.com/thennequin/ImWindow.git`

# Build ImWindow with DirectX 11 backend
> Only for Windows.

## Generate solution
For generate the *Visual Studio 2017* solution of *ImWindow* with DirectX 11 sample, run the batch file:

`scripts/build 2017.bat`

## Build solution
Open the generated solution

`.projects/vs2017/ImWindow.sln`

And run a build.

***

Windows SDK and DirectX are necessary for build ImWindow with the DX11 backend
[DirectX End-User Runtime](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=35)