
### Working with VoCol

#### VoCol on local machine

The only step that vocabulary contributors need to perform after cloning the repository, is to install pre-commit hook by running the following command (Windows): **VoColClient\Hooks\InstallHooks.sh** 

For linux based systems use: **sh VoColClient/Hooks/InstallHooks.sh** . 
It will ask for admin password for giving execute permission to the pre-commit hook.

The pre-commit hook will perform a syntax validation for each modified turtle file by posting them to a running web service in VoCol Server through **curl**.

This will prevent users from pushing turtle files which contain syntactic errors to the remote repository.

Yet, this step is optional. In any case the syntax validation will be performed in VoCol server.

#### VoCol on the GitHub

By using Turtle Editor which is attached to the repository, contributors can directly edit turtle files on GitHub Web Front-End. They will benefit from just-in-time syntax validation.

The following screen cast shows using of VoCol for vocabulary development.

<a href="https://drive.google.com/file/d/0By1pR7FDcH8oTFpIRWxfUHdNS1k/view?usp=sharing" target="_blank"><img src="https://raw.githubusercontent.com/vocol/vocol/master/Images/WorkingwithVoCol.png" 
alt="VoCol Usage" width="440" height="280" border="10" /></a>
