import os,traceback
import base
import re
import time

class RenameSqlServerNameTask(base.KiwiTask):
    def __init__(self):
        super(RenameSqlServerNameTask, self).__init__("RenameSqlServerNameTask")

    def run(self):
        hostName = self.getHostName()
        oldHostName = None
        SQL = 'SELECT @@SERVERNAME as XXXX'
        for i in range(10):
            cmdOUT = self.exeSqlWithSa(SQL)
            if 'Could not open a connection to SQL Server' in cmdOUT:
                self.logInfo("SQL server is still starting, wait 3 seconds for it...")
                time.sleep(3)
                continue
            else:
                self.logInfo("SQL server is started.")
                break

        outLines = cmdOUT.splitlines()
        if len(outLines) > 3 and outLines[0].strip() == 'XXXX':
            oldHostName = outLines[2].strip()

        self.logInfo("Old host name is: {0}, new host name is: {1}".format(oldHostName, hostName))
        if not hostName:
            self.logError("Could not get current machine host name!")
            return
        if not oldHostName:
            self.logError("Could not get the old host name defined in SQL server!")
            return

        hostName = hostName.upper()
        oldHostName = oldHostName.upper()

        if hostName <> oldHostName:
            sqlCMDs = [
                'sp_helpserver',
                'sp_dropserver \'{0}\''.format(oldHostName),
                'sp_addserver  \'{0}\', local '.format(hostName),
                'sp_helpserver',
                'CREATE LOGIN [{0}\Kiwi] FROM WINDOWS WITH DEFAULT_DATABASE=[master]'.format(hostName),
                'ALTER SERVER ROLE [sysadmin] ADD MEMBER [{0}\Kiwi]'.format(hostName)
            ]
            for SQL in sqlCMDs:
                self.exeSqlWithSa(SQL)


    def exeSqlWithSa(self, SQL):
        cmd = "sqlcmd -U sa -P Mapadm99 -Q \" {0} \"".format(SQL)
        output = self.runCMD(cmd)
        return output

class UpdateSQLDBTask(base.KiwiTask):
    def __init__(self, dbName):
        super(UpdateSQLDBTask, self).__init__("UpdateSQLDBTask")
        self.dbName =dbName

    def run(self):
        if self.dbName == 'espDB':
            return self.updateEspDB()
        elif self.dbName == 'kdgDB':
            return self.updateKdgDB()

    def updateEspDB(self):
        plantCodes = self.getPlantCodes()
        if plantCodes and len(plantCodes) == 1:
            self.logInfo("Got only one plant code back from MAP, good to go!")
            plantCode = plantCodes[0]
            self.logInfo("Chose the plant: " + plantCode)

            winsqlServer = self.getBundleHostName('winsql')
            linuxServer = self.getBundleHostName('linux')
            database = 'espDB'
            sqlSaUsername = self.getConfigWithDefault('sql.server', 'user_name', 'sa')
            sqlSaPassword = self.getConfigWithDefault('sql.server', 'user_pass', 'Mapadm99')
            hostDataSet = self.getConfigWithDefault('linux.server', 'dataset_name', 'kiwi')
            linuxHostUser = self.getConfigWithDefault('linux.server', 'user_name', 'kiwi')
            linuxHostUserClearPass = self.getConfigWithDefault('linux.server', 'user_pass', 'password')
            linuxHostEncryptedPassword = self.getEncryptedPass4SQL(linuxHostUserClearPass)

            driver = '{ODBC Driver 13 for SQL Server}'
            try:
                userGroupRecordID = mapRecordID = None
                import pyodbc
                connString = 'DRIVER=' + driver + ';PORT=1433;SERVER=' + winsqlServer + ';PORT=1443;DATABASE=' + database + ';UID=' + sqlSaUsername + ';PWD=' + sqlSaPassword
                self.logInfo("Connection: [" + connString + "]")
                sqlConnection = pyodbc.connect(connString)
                cursor = sqlConnection.cursor()
                SQL = "select id from infmapdataset where userid='{0}' and hostname='{1}'".format(sqlSaUsername, linuxServer)
                self.logInfo('Find existing MAP record with SQL: ' + SQL)
                cursor.execute(SQL)
                row = cursor.fetchone()
                if row:
                    mapRecordID = row[0]
                    self.logInfo("Already existed this record, Why! {0}".format(mapRecordID))
                else:



                    self.logInfo('')
                    SQL = "insert into infmapdataset(mainttime, userid, hostname, hostdataset, hostuser, hostpassword) values (CURRENT_TIMESTAMP, '{0}', '{1}','{2}','{3}','{4}')"\
                        .format(sqlSaUsername,linuxServer,hostDataSet, linuxHostUser, linuxHostEncryptedPassword)
                    self.logInfo('')
                    self.logInfo('Create MAP Dataset Record with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    SQL = "select id from infmapdataset where userid='{0}' and hostname='{1}'".format(sqlSaUsername, linuxServer)
                    self.logInfo('Read back newly created MAP Dataset Record with SQL: ' + SQL)
                    cursor.execute(SQL)
                    row = cursor.fetchone()
                    if row:
                        mapRecordID = row[0]
                        self.logInfo("Read back the newly inserted record id: {0}".format(mapRecordID))

                if not mapRecordID:
                    self.logError('Map record ID empty! Something wrong. Quit')
                    return False

                self.logInfo('')
                self.logInfo('Current plant code is: {} for Linux server: {} with user name: {} and password: {}'.format(plantCode, linuxServer, linuxHostUser, linuxHostEncryptedPassword))
                self.logInfo('')

                SQL = "select * from orgplant where plantcode = '{0}'".format(plantCode)
                plantRecordID = None
                self.logInfo("Find org plant with SQL: " + SQL)
                cursor.execute(SQL)
                row = cursor.fetchone()
                if row:
                    self.logInfo("Existing org plan record: " + str(row))
                    plantRecordID = row[0]
                    SQL = "update orgplant set mAPDatasetID = {0} where plantcode = '{1}'".format(mapRecordID, plantCode)
                    self.logInfo("Update Org Plant with SQL: " + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()
                    self.logInfo('Successfully update the org plant with the new MAP data set id!')
                else:
                    self.logError('\nNo ORG PLANT record for plant code: {} \n'.format(plantCode))
                    return False

                self.updateAgentTables(cursor, sqlConnection, mapRecordID)


                #Insert a new user and a group
                self.logInfo('\nCreate an user group: kiwicloud, may not be used')
                SQL = "insert into infuserGroup (mainttime, userid, name, description, priority, isadministrator) values (CURRENT_TIMESTAMP, CURRENT_USER,'kiwicloud','cloud user group',999, -1)"
                self.logInfo('\nCreate ESP User group with SQL: ' + SQL + '\n')
                try:
                    cursor.execute(SQL)
                    sqlConnection.commit()
                except:
                    self.logInfo("Failed to create user group: kiwicloud")

                isKiwiDevGroupExist = False
                SQL = "select id from infuserGroup where name = 'Kiwi Developer' or name = 'kiwicloud'"
                self.logInfo('\nRead back newly created user group Record with SQL: \n' + SQL)
                cursor.execute(SQL)
                row = cursor.fetchone()
                if row:
                    userGroupRecordID = row[0]
                    self.logInfo("Read back the 'Kiwi Developer' group id or newly inserted record id: {0}".format(userGroupRecordID))
                    row = cursor.fetchone()
                    if row:
                        isKiwiDevGroupExist = True
                    else:
                        self.logInfo('\nKiwi Developer Group dosent exist in this dataset \n')

                if not userGroupRecordID:
                    self.logError('User group <kiwicloud> record ID empty! Something wrong. Quit')
                    return False

                self.logInfo("\nLet's check the current ESP version!!! \n")
                espVersionID = None
                kiwiUserID = None

                SQL = "select value from infparameter WHERE name = 'Version ID'"
                self.logInfo('Read back ESP DB version with SQL: ' + SQL)
                cursor.execute(SQL)
                row = cursor.fetchone()
                if row:
                    espVersionID = row[0]
                    self.logInfo("Read back the version id: {0}".format(espVersionID))
                else:
                    self.logError('Cannot get version id! Something wrong. Quit')
                    return False


                if espVersionID.startswith('8.') and float(espVersionID[:3]) >= 8.5: #if version id >= 8.5
                    self.createDomainUsers(cursor, sqlConnection, userGroupRecordID, True)
                    SQL = "insert into infuser (mainttime, userid, name, primaryusergroupID, synchronizeemailwithactivedirectory) values (GETDATE(), CURRENT_USER, 'Kiwi', {0}, 0)".format(userGroupRecordID)
                    self.logInfo('Create ESP User with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    SQL = "select ID from infuser WHERE name = 'Kiwi'"
                    self.logInfo('Read back Kiwi User ID with SQL: ' + SQL)
                    cursor.execute(SQL)
                    row = cursor.fetchone()
                    if row:
                        kiwiUserID = row[0]
                        self.logInfo("Read back the Kiwi User id: {0}".format(kiwiUserID))

                    #Update the membership
                    SQL = "INSERT INTO infUserMembership (mainttime, userid, userGroupID, memberID) values (GETDATE(), CURRENT_USER, {0}, {1})".format(userGroupRecordID, kiwiUserID)
                    self.logInfo('Set Kiwi User Membership with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    #set activity access rights
                    SQL = "INSERT INTO infActivityAccessRight (mainttime, userid, activityID, userGroupID) SELECT GETDATE(), CURRENT_USER,	infActivity.ID, {0}	FROM infActivity LEFT JOIN infActivityAccessRight ON activityID = infActivity.ID AND userGroupID = {1} WHERE userGroupID IS NULL".format(userGroupRecordID,userGroupRecordID)
                    self.logInfo('Set kiwicloud group activity access rights with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    if not isKiwiDevGroupExist:
                        #set plant access rights
                        SQL = "INSERT INTO infPlantAccessRight (mainttime, userID, plantID, userGroupID) values (GETDATE(), CURRENT_USER, {0}, {1})".format(plantRecordID, userGroupRecordID)
                        self.logInfo('Set plant access rights for group with SQL: ' + SQL)
                        cursor.execute(SQL)
                        sqlConnection.commit()

                else: #if if version id< 8.5
                    self.createDomainUsers(cursor, sqlConnection, userGroupRecordID, False)
                    SQL = "UPDATE infparameter SET value = 'Mixed' WHERE name = 'Group hierarchy mode' AND value <> 'Mixed'"
                    self.logInfo('Update group hierarchy mode with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    SQL = "insert into infuser (mainttime, userid, name, userGroupID) values(CURRENT_TIMESTAMP,CURRENT_USER,'Kiwi', {0})".format(userGroupRecordID)
                    self.logInfo('Create ESP User with SQL: ' + SQL)
                    cursor.execute(SQL)
                    sqlConnection.commit()

                    if not isKiwiDevGroupExist:
                        SQL = "insert into infaccessRight(mainttime, userid,activityid,usergroupid) select CURRENT_TIMESTAMP, 'kiwicloud',id, {0} from infactivity".format(userGroupRecordID)
                        self.logInfo('Update ESP User access rights with SQL: ' + SQL)
                        cursor.execute(SQL)
                        sqlConnection.commit()
                    else:
                        self.logInfo('Given that Kiwi Developer Group exists, assuming that that group has needed permissions.')

                buildName = self.getConfig('kdg.server','build_name')
                if buildName:
                    SQL = "select scope,value from infparameter where name = 'KDG server name'"
                    self.logInfo('Read kdg server value SQL: ' + SQL)
                    cursor.execute(SQL)
                    row = cursor.fetchone()
                    if row:
                        kdgServerName = self.getBundleHostName('win')
                        self.logInfo("KDG Server name read by bundle role win from /etc/hosts file is: {0}".format(kdgServerName))
                        SQL = "update infparameter set value = '{0}' where name = 'KDG server name'".format(kdgServerName)
                        self.logInfo('Update KDG Server name with SQL: ' + SQL)
                        cursor.execute(SQL)
                        sqlConnection.commit()
                    else:
                        self.logError("Did not find the kdg server name record in database espDB!!!")
                else:
                    self.logInfo("No KDG server build, skip setting the KDG server name value in ESP database.")

                return True
            except:
                err = traceback.format_exc()
                self.logError(err)
                self.logError('Could not access/update SQL Server!')

        else:
            self.logError("Retrieved unexpected {0} plant codes: {1}, from MAP, stop processing".format(len(plantCodes), str(plantCodes)))
            return False

    def getPlantCodes(self):
        """ Get plant codes from map linux machine, return an array"""
        codes = []

        linuxHostName = self.getBundleHostName('linux')
        fileName = 'plantCodes.txt'

        userName = self.getConfigWithDefault('linux.server', 'user_name', 'kiwi')
        serverPath = '/home/' + userName
        userPass = self.getConfigWithDefault('linux.server', 'user_pass', 'password')
        protocol = 'scp'
        localFileName = os.path.join(self.downloadDir, 'plantCodes.txt')

        self.downloadFile(protocol, userName, userPass, linuxHostName, serverPath, fileName, localFileName, True, False)
        if os.path.exists(localFileName):
            f = open(localFileName, 'r')
            lines = f.readlines()
            f.close()
            reExpr = re.compile('\d,.+,')
            for line in lines:
                if reExpr.match(line):
                    self.logInfo('Find plant: ' + line)
                    codes.append(line.split(',')[1])
        else:
            self.logError('Could not download the /home/?/plantCodes.txt file from: ' + linuxHostName)

        return codes

    def updateKdgDB(self):
        self.logError("Not implemented YET!!!!!")
        self.logError("Not implemented YET!!!!!")
        self.logError("Not implemented YET!!!!!")

    def createDomainUsers(self, cursor, sqlConnection, userGroupRecordID, above850):
        if above850:
            groupColumnName = 'primaryusergroupID'
            SQL = "update infusergroup set sid='S-1-5-21-2158144659-395208004-226248316-1187' where name='Kiwi Developer'"
            self.logInfo('Update Kiwi Developer group SID for all developers...')
            self.logInfo(SQL)
            try:
                cursor.execute(SQL)
                sqlConnection.commit()
                self.logInfo('Done update KiwiDeveloper Group SID to: S-1-5-21-2158144659-395208004-226248316-1187')
            except:
                err = traceback.format_exc()
                self.logError(err)
        else:
            groupColumnName = 'userGroupID'

        user_id_list = ['jane.agnew',
                    'philip.harris',
                    'judy.zhu',
                    'maylene.so',
                    'rajul.nair',
                    'mike.treadgold',
                    'andre.vanzyl',
                    'cherie.tait',
                    'gayatri.sharma',
                    'michelle.cho',
                    'paul.adelman',
                    'gail.taylor',
                    'jonathan.marsh',
                    'melody.yam',
                    'mao.li']

        for id in user_id_list:
            SQL = "insert into infuser (mainttime, userid, name, {2}) values(CURRENT_TIMESTAMP,'KIWINZ\{0}', '{0}', {1})".format(id, userGroupRecordID, groupColumnName)
            self.logInfo('Create ESP User with SQL: ' + SQL)
            try:
                cursor.execute(SQL)
                sqlConnection.commit()
            except:
                err = traceback.format_exc()
                self.logError(err)

    def updateAgentTables(self, cursor, sqlConnection, mapRecordID):
        #get current windows machine name
        winHostName = self.getBundleHostName('win')
        SQL = 'insert into agtagentServer(mainttime, userID, name) values(GETDATE(), \'KP update server\', \'{}\')'.format(winHostName)
        try:
            self.logInfo('Create a new record for windows agent host: ' + winHostName)
            cursor.execute(SQL)
            sqlConnection.commit()
            SQL = "select ID from agtagentServer WHERE name = '{}'".format(winHostName)
            self.logInfo('Read back Agent Server ID with SQL: ' + SQL)
            cursor.execute(SQL)
            row = cursor.fetchone()
            if row:
                agentServerID = row[0]
                self.logInfo("Read back the Agent Server id: {0}".format(agentServerID))
            else:
                self.logError('Could not find the agent server record for host: ' + winHostName)
                return

            SQL = 'update agtAgent set mAPDatasetID = {}, agentServerID = {}'.format(mapRecordID, agentServerID)
            self.logInfo('update all agents with new map dataset id: {} and new agent server id: {}'.format(mapRecordID, agentServerID))
            cursor = sqlConnection.cursor()
            cursor.execute(SQL)
            sqlConnection.commit()

            SQL = 'update mscMessage set mAPDatasetID = {}'.format(mapRecordID)
            self.logInfo('update all agents messages with new map dataset id: {}'.format(mapRecordID))
            cursor = sqlConnection.cursor()
            cursor.execute(SQL)
            sqlConnection.commit()
        except:
            err = traceback.format_exc()
            self.logError(err)

    def getEncryptedPass4SQL(self, clearPass):
        import math
        length = len(clearPass)
        keyV = int(math.floor(math.sqrt(length * 81) + 23))
        encryptedPass = []
        for oldChar in clearPass:
            newCharV = chr(ord(oldChar) ^ keyV)
            encryptedPass.append(newCharV)

        return ''.join(encryptedPass)
