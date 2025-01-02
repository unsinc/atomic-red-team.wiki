***
**[THIS CONTENT MAY BE OUT OF DATE - PLEASE SEE "[GETTING STARTED](https://github.com/unsinc/atomic-red-team/wiki/Getting-started)"]**
***


Atomic Red Team is a library of simple tests that every security team can execute to test their controls. Tests are focused, have few dependencies, and are defined in a structured format that can be used by automation frameworks.

We can visualize how well Atomic Red Team covers the MITRE ATT&CK TTPs by viewing the available atomic tests on the MITRE ATT&CK Navigator.
* [All Operating Systems](https://mitre-attack.github.io/attack-navigator/enterprise/#layerURL=https://raw.githubusercontent.com/unsinc/atomic-red-team/master/atomics/Indexes/Attack-Navigator-Layers/art-navigator-layer.json)
* [Windows](https://mitre-attack.github.io/attack-navigator/enterprise/#layerURL=https://raw.githubusercontent.com/unsinc/atomic-red-team/master/atomics/Indexes/Attack-Navigator-Layers/art-navigator-layer-windows.json)
* [Linux](https://mitre-attack.github.io/attack-navigator/enterprise/#layerURL=https://raw.githubusercontent.com/unsinc/atomic-red-team/master/atomics/Indexes/Attack-Navigator-Layers/art-navigator-layer-linux.json)
* [macOS](https://mitre-attack.github.io/attack-navigator/enterprise/#layerURL=https://raw.githubusercontent.com/unsinc/atomic-red-team/master/atomics/Indexes/Attack-Navigator-Layers/art-navigator-layer-macos.json)

The colored items on the matrix indicate that at least one atomic test exists for the given technique.

![image](https://user-images.githubusercontent.com/22311332/120867829-fa751f00-c54f-11eb-998b-e5583aa9bb4b.png)

For more information on atomic test coverage checkout out the other Markdown, CSV, and YAML indexes in [the Indexes folder](https://github.com/unsinc/atomic-red-team/tree/master/atomics/Indexes).

## The Github Repository Structure
There are several folders in the repository but the most important one is the "atomics" folder, because that is where all of the atomic tests are defined. A description of the folders is given below, but the majority of people interacting with the project just need to know about the "atomics" folder.

### The "atomics" folder
The [atomics folder](https://github.com/unsinc/atomic-red-team/tree/master/atomics) contains all the atomic test definition files. They are organized in folders by their MITRE ATT&CK technique numbers (or T#, e.g. T1003.001).

![image](https://user-images.githubusercontent.com/22311332/89959333-666d4c00-dbf9-11ea-85e8-49ef5e532716.png)

Inside of each Technique folder is the test definition file in YAML format, and another version of the same information in a markdown (md) file. The markdown files are provided as a convenience because they are friendlier to read. The technique folder may optionally contain a `src` and `bin` directory as well for supporting files. 

![image](https://user-images.githubusercontent.com/22311332/89959356-78e78580-dbf9-11ea-948b-2f9b74081319.png)

Try clicking on one of the markdown files to see the atomic tests, such as [T1003.001.md](https://github.com/unsinc/atomic-red-team/blob/master/atomics/T1003.001/T1003.001.md) that are included in that folder.

The `atomics` folder also contains one special folder called `Indexes` that lists all the tests in various formats including Markdown, CSV and YAML.

* Peruse the Complete list of Atomic Tests ([md](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-Markdown/index.md), [csv](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-CSV/index.csv)) and the [ATT&CK Matrix](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Matrices/matrix.md)
  - Windows [Matrix](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Matrices/windows-matrix.md) and tests by tactic ([md](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-Markdown/windows-index.md), [csv](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-CSV/windows-index.csv))
  - MacOS [Matrix](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Matrices/macos-matrix.md) and tests by tactic ([md](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-Markdown/macos-index.md), [csv](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-CSV/macos-index.csv))
  - Linux [Matrix](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Matrices/linux-matrix.md) and tests by tactic ([md](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-Markdown/linux-index.md), [csv](https://github.com/unsinc/atomic-red-team/blob/master/atomics/Indexes/Indexes-CSV/linux-index.csv))

### The "bin" folder
The [bin folder](https://github.com/unsinc/atomic-red-team/tree/master/bin) contains scripts that are automatically run when a pull request is merged, such as generating the markdown files from the yaml test definition files and generating unique test GUIDs for each test.
### The "docs" folder
The [docs folder](https://github.com/unsinc/atomic-red-team/tree/master/docs) contains the web page content for the [https://atomicredteam.io/](https://atomicredteam.io/) site.
### The "atomic_red_team" folder (atomic-red-team/atomic_red_team)
The [atomic_red_team folder](https://github.com/unsinc/atomic-red-team/tree/master/atomic_red_team) contains a spec.yaml file that defines the expected format for the atomic test definition yaml files. It also contains the template for the markdown files and some other helper scripts.