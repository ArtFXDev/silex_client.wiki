## Prerequisites

### Github rights

**ArtfxDev** is the organisation that holds silex repositories. You need to be member of the organisation and a pipeline team developer to get the applications rights.

### Account on kitsu

Kitsu is the silex database.
- You need an account on it, and to be registered as a member of the TEST_PIPE project.
- Then connect to : http://kitsu.prod.silex.artfx.fr
- If password change is needed, ask the TD team

### Python 3.7

For 2021-2022 pipeline, python 3.7.x is needed. You can find it here : https://www.python.org/downloads/windows/

Last version at the time of this doc's writing was 3.7.9.

### Rez

Download Rez 2.95.0 source release from https://github.com/nerdvegas/rez/releases

Open a shell in admin mode and install Rez with:

```
python ./install.py -v C:/rez/__install__
```

Add to path:
```
C:\rez\__install__\Scripts\rez
```

Set a REZ_CONFIG_FILE environment variable to `\\prod.silex.artfx.fr/rez/windows/config/rezconfig.py`

Close terminal and reopen it still with admin rights. Install basic packages with:
```
rez bind -i C:/rez/packages --quickstart
```


## Installation
```bash
# Simple global install
$ pip install git+https://github.com/ArtFXDev/silex_client.git

# Rez package install (require rez installed)
$ rez pip -i git+https://github.com/ArtFXDev/silex_client.git
```
