# 1. `adduser`
 Categories: USER_MANAGEMENT
1. `adduser [login]`
# 2. `apk`
 Categories: PACKAGE_MANAGEMENT
1. `apk add [packages...]` Categories: INSTALL_PACKAGES
2. `apk del [packages...]` Categories: UNINSTALL_PACKAGES
3. `apk fix`
4. `apk update` Categories: UPDATE_PACKAGES
5. `apk info`
6. `apk search`
7. `apk upgrade [packages...]` Categories: UPGRADE_PACKAGES
8. `apk cache`
9. `apk version`
10. `apk index`
11. `apk fetch`
12. `apk audit`
13. `apk verify`
14. `apk dot`
15. `apk policy <package>`
16. `apk stats`
17. `apk manifest`
# 3. `apt-add-repository`
 Categories: PACKAGE_MANAGEMENT
1. `apt-add-repository <repository>`
# 4. `apt-get`
 Categories: PACKAGE_MANAGEMENT
1. `apt-get install [packages...]` Categories: INSTALL_PACKAGES
2. `apt-get purge [packages...]`
3. `apt-get remove [packages...]` Categories: UNINSTALL_PACKAGES
4. `apt-get source <package>`
5. `apt-get build-dep [packages...]`
6. `apt-get clean`
7. `apt-get autoclean`
8. `apt-get autoremove [packages...]`
9. `apt-get check`
10. `apt-get update` Categories: UPDATE_PACKAGES
11. `apt-get upgrade [packages...]` Categories: UPGRADE_PACKAGES
12. `apt-get dist-upgrade` Categories: UPGRADE_PACKAGES
# 5. `apt-key`
 Categories: PACKAGE_MANAGEMENT
1. `apt-key add <filename>`
2. `apt-key del <keyid>`
3. `apt-key export <keyid>`
4. `apt-key exportall`
5. `apt-key list`
6. `apt-key finger`
7. `apt-key fingerprint <key>`
8. `apt-key adv`
9. `apt-key update`
10. `apt-key net-update`
# 6. `apt`
 Categories: PACKAGE_MANAGEMENT
1. `apt install [packages...]` Categories: INSTALL_PACKAGES
2. `apt remove [packages...]` Categories: UNINSTALL_PACKAGES
3. `apt clean`
4. `apt autoclean`
5. `apt autoremove [packages...]`
6. `apt update` Categories: UPDATE_PACKAGES
7. `apt upgrade [packages...]` Categories: UPDATE_PACKAGES
8. `apt clean`
# 7. `basename`
 Categories: FILE_SYSTEM,UTILS
1. `basename`
# 8. `bash`
 Categories: SHELL
1. `bash`
# 9. `bundle`
 Categories: PACKAGE_MANAGEMENT
1. `bundle install` Categories: INSTALL_PACKAGES
2. `bundle update` Categories: UPDATE_PACKAGES
3. `bundle cache`
4. `bundle exec`
5. `bundle config`
6. `bundle help`
7. `bundle add <name>` Categories: INSTALL_PACKAGES
8. `bundle remove <name>` Categories: UNINSTALL_PACKAGES
9. `bundle exec`
# 10. `cat`
 Categories: PRINT
1. `cat [PATH...]`
# 11. `cd`
 Categories: NAVIGATION,FILE_SYSTEM
1. `cd <path>`
# 12. `chmod`
 Categories: FILE_PERMISSIONS
1. `chmod <mode> [paths...]`
2. `chmod [paths...]`
# 13. `chown`
 Categories: FILE_PERMISSIONS
1. `chown [paths...]`
2. `chown <owner> [paths...]`
# 14. `cmake`
 Categories: BUILD_SYSTEM
1. `cmake [options...]` Categories: BUILD_PACKAGES
2. `cmake`
3. `cmake` Categories: INSTALL_PACKAGES
4. `cmake`
5. `cmake [pathToSourceOrBuild]`
# 15. `codecov`
 Categories: CODE_COVERAGE
1. `codecov [args...]`
# 16. `composer`
 Categories: PACKAGE_MANAGEMENT
1. `composer [args...]`
# 17. `conda`
 Categories: PACKAGE_MANAGEMENT
1. `conda install [packages...]` Categories: INSTALL_PACKAGES
2. `conda remove [packages...]` Categories: UNINSTALL_PACKAGES
3. `conda update [packages...]` Categories: UPDATE_PACKAGES
4. `conda create`
5. `conda activate <environement>`
6. `conda deactivate`
7. `conda search <term>`
8. `conda list`
9. `conda info`
# 18. `./configure`
 Categories: BUILD_SYSTEM
1. `./configure [ignores...]`
# 19. `coverage`
 Categories: CODE_COVERAGE
1. `coverage [args...]`
# 20. `coveralls`
 Categories: CODE_COVERAGE
1. `coveralls [args...]`
# 21. `cp`
 Categories: FILE_SYSTEM
1. `cp [paths...]`
# 22. `ctest`
 Categories: TEST_PACKAGES
1. `ctest [args...]`
# 23. `curl`
 Categories: DOWNLOAD
1. `curl [url]`
# 24. `diff`
 Categories: DIFF
1. `diff [args...]`
# 25. `dnf`
 Categories: PACKAGE_MANAGEMENT
1. `dnf install [packages...]` Categories: INSTALL_PACKAGES
2. `dnf debuginfo-install [packages...]` Categories: INSTALL_PACKAGES
3. `dnf clean all`
4. `dnf update` Categories: UPDATE_PACKAGES
5. `dnf upgrade` Categories: UPGRADE_PACKAGES
6. `dnf check-update`
7. `dnf autoremove`
8. `dnf builddep [packages...]` Categories: BUILD_PACKAGES
# 26. `docker-php-ext-install`
 Categories: PACKAGE_MANAGEMENT
1. `docker-php-ext-install [packages...]` Categories: INSTALL_PACKAGES
# 27. `docker`
 Categories: VIRTUALIZATION
1. `docker run`
2. `docker exec`
3. `docker ps`
4. `docker build`
5. `docker pull`
6. `docker push`
7. `docker images`
8. `docker login`
9. `docker login azure`
10. `docker logout`
11. `docker logout azure`
12. `docker search`
13. `docker version`
14. `docker info`
# 28. `dotnet`
 Categories: BUILD_SYSTEM
1. `dotnet build [options...]` Categories: BUILD_PACKAGES
2. `dotnet build-server [options...]` Categories: BUILD_PACKAGES
3. `dotnet clean [options...]`
4. `dotnet exec [options...]`
5. `dotnet help [options...]`
6. `dotnet migrate [options...]`
7. `dotnet msbuild [options...]`
8. `dotnet new [options...]`
9. `dotnet pack [options...]`
10. `dotnet publish [options...]`
11. `dotnet restore [options...]`
12. `dotnet run [options...]`
13. `dotnet sdk check [options...]`
14. `dotnet sln [options...]`
15. `dotnet store [options...]`
16. `dotnet test [options...]` Categories: TEST_PACKAGES
# 29. `dpkg-architecture`
 Categories: PACKAGE_MANAGEMENT
1. `dpkg-architecture`
# 30. `dpkg`
 Categories: PACKAGE_MANAGEMENT
1. `dpkg <dir>`
2. `dpkg <dir>`
3. `dpkg`
# 31. `echo`
 Categories: PRINT
1. `echo [items...]`
# 32. `exit`
 Categories: CONTROL_FLOW
1. `exit <code>`
# 33. `export`
 Categories: ENVIRONMENT
1. `export <target>`
# 34. `false`
 Categories: UTILS
1. `false`
# 35. `find`
 Categories: FILE_SYSTEM,SEARCH
1. `find <target>`
# 36. `firefox`
 Categories: BROWSER
1. `firefox <url>`
# 37. `gem`
 Categories: PACKAGE_MANAGEMENT
1. `gem install [gems...]` Categories: INSTALL_PACKAGES
2. `gem update [gems...]` Categories: UPGRADE_PACKAGES
3. `gem cleanup`
4. `gem list`
5. `gem build <path>` Categories: BUILD_PACKAGES
# 38. `gh`
 Categories: 
1. `gh auth`
2. `gh auth login`
3. `gh auth logout`
4. `gh auth refresh`
5. `gh auth setup-git`
6. `gh auth status`
7. `gh auth token`
8. `gh browse`
9. `gh codespace`
10. `gh codespace code`
11. `gh codespace cp`
12. `gh codespace create`
13. `gh codespace delete`
14. `gh codespace edit`
15. `gh codespace jupyter`
16. `gh codespace list`
17. `gh codespace logs`
18. `gh codespace ports`
19. `gh codespace ports forward`
20. `gh codespace ports visibility`
21. `gh codespace rebuild`
22. `gh codespace ssh`
23. `gh codespace stop`
24. `gh codespace view`
25. `gh gist`
26. `gh gist clone`
27. `gh gist create`
28. `gh gist delete`
29. `gh gist edit`
30. `gh gist list`
31. `gh gist rename`
32. `gh gist view`
33. `gh issue`
34. `gh issue create`
35. `gh issue list`
36. `gh issue status`
37. `gh org`
38. `gh org list`
39. `gh pr`
40. `gh pr create`
41. `gh pr list`
42. `gh pr status`
43. `gh project`
44. `gh project close`
45. `gh project copy`
46. `gh project create`
47. `gh project delete`
48. `gh project edit`
49. `gh project field-create`
50. `gh project field-delete`
51. `gh project field-list`
52. `gh project item-add`
53. `gh project item-archive`
54. `gh project item-create`
55. `gh project item-delete`
56. `gh project item-edit`
57. `gh project item-list`
58. `gh project list`
59. `gh project mark-template`
60. `gh project view`
61. `gh release`
62. `gh release create`
63. `gh release list`
64. `gh repo`
65. `gh repo create`
66. `gh repo list`
# 39. `git`
 Categories: VERSION_CONTROL
1. `git submodule init`
2. `git submodule update`
3. `git pull` Categories: VERSION_CONTROL_PULL
4. `git remote set-url <target> <url>`
5. `git reset <target>`
6. `git rev-parse <target>`
7. `git clone <url> [directory]` Categories: VERSION_CONTROL_CLONE
8. `git init`
9. `git checkout <target>`
10. `git gc`
11. `git config <setting> <value>`
12. `git fetch [args...]`
13. `git describe`
14. `git commit`
15. `git diff [...args]` Categories: DIFF
16. `git cat-file <file>` Categories: PRINT
17. `git clean`
18. `git`
# 40. `go`
 Categories: BUILD_SYSTEM,DEVELOPMENT
1. `go get [packages...]` Categories: INSTALL_PACKAGES
2. `go vet`
3. `go fmt`
4. `go version`
5. `go install [packages...]` Categories: INSTALL_PACKAGES
6. `go test [packages...]` Categories: TEST_PACKAGES
7. `go clean`
8. `go build [packages...]` Categories: BUILD_PACKAGES
9. `go mod [arg]`
10. `go env [arg]` Categories: ENVIRONMENT
11. `go generate [path]`
12. `go list [path]`
# 41. `google-chrome`
 Categories: BROWSER
1. `google-chrome <URL>`
# 42. `gpg`
 Categories: SECURITY
1. `gpg [targets...]`
# 43. `./gradlew`
 Categories: PACKAGE_MANAGEMENT
1. `./gradlew install` Categories: INSTALL_PACKAGES
2. `./gradlew build` Categories: BUILD_PACKAGES
3. `./gradlew clean`
4. `./gradlew test` Categories: TEST_PACKAGES
5. `./gradlew assemble`
6. `./gradlew publish` Categories: PUBLISH_PACKAGES
# 44. `grep`
 Categories: SEARCH,FILE_SYSTEM
1. `grep <pattern> [paths...]`
# 45. `groupadd`
 Categories: USER_MANAGEMENT
1. `groupadd <group>`
# 46. `jq`
 Categories: DATA_PROCESSING
1. `jq <filter> [PATH...]`
# 47. `ldconfig`
 Categories: 
1. `ldconfig`
# 48. `ln`
 Categories: FILE_SYSTEM
1. `ln <target> <link>`
2. `ln <target>`
3. `ln [targets...]`
4. `ln [targets...]`
5. `ln [targets...]`
# 49. `locale-gen`
 Categories: LOCALIZATION
1. `locale-gen`
# 50. `ls`
 Categories: FILE_SYSTEM
1. `ls [PATH...]`
# 51. `make`
 Categories: BUILD_SYSTEM
1. `make [target] [args...]` Categories: BUILD_PACKAGES
# 52. `md5`
 Categories: HASH
1. `md5 [paths...]`
# 53. `mkdir`
 Categories: FILE_SYSTEM
1. `mkdir [paths...]`
# 54. `mktemp`
 Categories: FILE_SYSTEM
1. `mktemp [template]`
# 55. `mv`
 Categories: FILE_SYSTEM
1. `mv [paths...]`
# 56. `mvn`
 Categories: PACKAGE_MANAGEMENT
1. `mvn install` Categories: INSTALL_PACKAGES
2. `mvn clean`
3. `mvn compile` Categories: BUILD_PACKAGES
4. `mvn test` Categories: TEST_PACKAGES
5. `mvn package` Categories: BUILD_PACKAGES
6. `mvn deploy` Categories: DEPLOY_PACKAGES
# 57. `node`
 Categories: DEVELOPMENT
1. `node [args...]`
# 58. `npm`
 Categories: PACKAGE_MANAGEMENT
1. `npm install [packages...]` Categories: INSTALL_PACKAGES
2. `npm i [packages...]` Categories: INSTALL_PACKAGES
3. `npm add [packages...]` Categories: INSTALL_PACKAGES
4. `npm ci` Categories: INSTALL_PACKAGES
5. `npm uninstall [packages...]` Categories: UNINSTALL_PACKAGES
6. `npm remove [packages...]` Categories: UNINSTALL_PACKAGES
7. `npm build [folder]` Categories: BUILD_PACKAGES
8. `npm TEST [args...]` Categories: TEST_PACKAGES
9. `npm run build [args...]` Categories: BUILD_PACKAGES
10. `npm run [args...]` Categories: RUN_PACKAGES
11. `npm run-script [args...]` Categories: RUN_PACKAGES
12. `npm cache clean`
13. `npm cache rm`
14. `npm cache clear`
15. `npm config set <key> <value>`
16. `npm config set <combined>`
17. `npm link`
18. `npm prune [packages...]` Categories: UNINSTALL_PACKAGES
19. `npm`
# 59. `nproc`
 Categories: SYSTEM_INFO
1. `nproc`
# 60. `pecl`
 Categories: PACKAGE_MANAGEMENT
1. `pecl -v [options...]`
2. `pecl -q [options...]`
3. `pecl -c  [options...]`
4. `pecl -C  [options...]`
5. `pecl -d  [options...]`
6. `pecl -D  [options...]`
7. `pecl -G [options...]`
8. `pecl -S [options...]`
9. `pecl -s [options...]`
10. `pecl -y  [options...]`
11. `pecl -V [options...]`
12. `pecl build [options...]` Categories: BUILD_PACKAGES
13. `pecl bundle [options...]`
14. `pecl channel-alias [options...]`
15. `pecl channel-delete [options...]`
16. `pecl channel-discover [options...]`
17. `pecl channel-info [options...]`
18. `pecl channel-login [options...]`
19. `pecl channel-logout [options...]`
20. `pecl channel-update [options...]`
21. `pecl clear-cache [options...]`
22. `pecl config-create [options...]`
23. `pecl config-get [options...]`
24. `pecl config-help [options...]`
25. `pecl config-set [options...]`
26. `pecl config-show [options...]`
27. `pecl convert [options...]`
28. `pecl cvsdiff [options...]` Categories: DIFF
29. `pecl cvstag [options...]`
30. `pecl download [options...]`
31. `pecl download-all [options...]`
32. `pecl info [options...]`
33. `pecl install [options...]`
34. `pecl list [options...]`
35. `pecl list-all [options...]`
36. `pecl list-channels [options...]`
37. `pecl list-files [options...]`
38. `pecl list-upgrades [options...]`
39. `pecl login [options...]`
40. `pecl logout [options...]`
41. `pecl make-rpm-spec [options...]`
42. `pecl makerpm [options...]`
43. `pecl package [options...]`
44. `pecl package-dependencies [options...]`
45. `pecl package-validate [options...]`
46. `pecl pickle [options...]`
47. `pecl remote-info [options...]`
48. `pecl remote-list [options...]`
49. `pecl run-scripts [options...]`
50. `pecl run-tests [options...]` Categories: TEST_PACKAGES
51. `pecl search [options...]`
52. `pecl shell-test [options...]`
53. `pecl sign [options...]`
54. `pecl svntag [options...]`
55. `pecl uninstall [options...]` Categories: UNINSTALL_PACKAGES
56. `pecl update-channels [options...]`
57. `pecl upgrade [options...]` Categories: UPGRADE_PACKAGES
58. `pecl upgrade-all [options...]` Categories: UPGRADE_PACKAGES
# 61. `php`
 Categories: DEVELOPMENT
1. `php [script] [args...]`
# 62. `pip`
 Categories: PACKAGE_MANAGEMENT
1. `pip install [targets...]` Categories: INSTALL_PACKAGES
2. `pip uninstall [targets...]` Categories: UNINSTALL_PACKAGES
3. `pip freeze`
4. `pip`
# 63. `printf`
 Categories: PRINT
1. `printf <format> [ARGS...]`
# 64. `pwd`
 Categories: FILE_SYSTEM,UTILS
1. `pwd`
# 65. `pytest`
 Categories: TEST_PACKAGES
1. `pytest [args...]`
# 66. `python`
 Categories: DEVELOPMENT
1. `python [args...]`
2. `python`
# 67. `rm`
 Categories: FILE_SYSTEM
1. `rm [paths...]`
# 68. `rpm`
 Categories: PACKAGE_MANAGEMENT
1. `rpm <package>`
2. `rpm [options...]`
3. `rpm [packages...]` Categories: INSTALL_PACKAGES
4. `rpm [packages...]` Categories: UPGRADE_PACKAGES
5. `rpm [packages...]`
6. `rpm [packages...]`
# 69. `sed`
 Categories: REGEX
1. `sed <expression> [paths...]`
2. `sed [paths...]`
3. `sed [paths...]`
4. `sed [paths...]`
5. `sed [paths...]`
# 70. `set`
 Categories: ENVIRONMENT
1. `set [args]`
# 71. `sh`
 Categories: SHELL
1. `sh`
# 72. `sha256sum`
 Categories: HASH
1. `sha256sum [files...]`
# 73. `sha512sum`
 Categories: HASH
1. `sha512sum [files...]`
# 74. `sort`
 Categories: 
1. `sort [PATH...]`
# 75. `sudo`
 Categories: PRIVILEGES
1. `sudo`
# 76. `swift`
 Categories: 
1. `swift`
# 77. `tar`
 Categories: ARCHIVE,FILE_SYSTEM
1. `tar [args...]`
# 78. `tee`
 Categories: PRINT
1. `tee [PATH...]`
# 79. `touch`
 Categories: FILE_SYSTEM
1. `touch [PATH...]`
# 80. `true`
 Categories: UTILS
1. `true`
# 81. `unzip`
 Categories: ARCHIVE
1. `unzip <file> [items...]`
# 82. `useradd`
 Categories: USER_MANAGEMENT
1. `useradd [login]`
2. `useradd [login]`
3. `useradd [login]`
4. `useradd [login]`
5. `useradd [login]`
6. `useradd [login]`
# 83. `wc`
 Categories: FILE_SYSTEM,UTILS
1. `wc [paths...]`
# 84. `wget`
 Categories: DOWNLOAD
1. `wget <url>`
# 85. `which`
 Categories: UTILS
1. `which [program...]`
# 86. `xargs`
 Categories: UTILS
1. `xargs [PATH...]`
# 87. `yarn`
 Categories: PACKAGE_MANAGEMENT
1. `yarn add [modules...]` Categories: INSTALL_PACKAGES
2. `yarn audit` Categories: AUDIT_PACKAGES
3. `yarn autoclean`
4. `yarn bin <executable>`
5. `yarn lint`
6. `yarn cache list`
7. `yarn cache clean [modules...]`
8. `yarn cache dir`
9. `yarn global add [modules...]`
10. `yarn install` Categories: INSTALL_PACKAGES
11. `yarn run <script>` Categories: RUN_PACKAGES
12. `yarn <script>` Categories: RUN_PACKAGES
13. `yarn` Categories: INSTALL_PACKAGES
# 88. `yum`
 Categories: PACKAGE_MANAGEMENT
1. `yum remove [packages...]` Categories: UNINSTALL_PACKAGES
2. `yum erase [packages...]` Categories: UNINSTALL_PACKAGES
3. `yum clean all`
4. `yum update [packages...]` Categories: UPDATE_PACKAGES
5. `yum upgrade [packages...]` Categories: UPGRADE_PACKAGES
6. `yum install [packages...]` Categories: INSTALL_PACKAGES
7. `yum localinstall [packages...]` Categories: INSTALL_PACKAGES
8. `yum groupinstall [packages...]` Categories: INSTALL_PACKAGES
9. `yum versionlock [packages...]`
10. `yum makecache`