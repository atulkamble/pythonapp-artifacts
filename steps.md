```
// azure artifacts 

1. create repo 

https://github.com/atulkamble/pythonapp-artifacts

2. Azure DevOps 

Create pipeline - select repo 

3. Build and Run Pipeline

# Starter pipeline
# Start with a minimal pipeline that you can customize to build and deploy your code.
# Add steps that build, run tests, deploy, and more:
# https://aka.ms/yaml

trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- script: echo Hello, world!
  displayName: 'Run a one-line script'

- script: |
    echo Add other tasks to build, test, and deploy your project.
    echo See https://aka.ms/yaml
  displayName: 'Run a multi-line script'

>>

4. Build and Run 

5. create feed - myfeed 

pip install twine keyring artifacts-keyring

6. 

// Manual

python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade build twine keyring artifacts-keyring

python -m build &&
python -m twine check dist/* &&
python -m twine upload --config-file .pypirc -r myfeed dist/*






```
