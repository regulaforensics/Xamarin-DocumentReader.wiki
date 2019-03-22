Field logical types determined by the constants of the `EVisualFieldType` (Android) and `FieldType` (iOS) enumerations:
<table>
  <tr align="center"><td colspan="2"><strong>Constant</strong></td><td rowspan="2"><strong>Description</strong></td></tr>
  <tr align="center"><td><strong>Android</strong></td><td><strong>iOS</strong></td></tr>
  <tr><td>FtDocumentClassCode</td><td>Document_Class_Code</td><td>Document class code</td></tr>
  <tr><td>FtDocumentNumber</td><td>Document_Number</td><td>Document number</td></tr>
  <tr><td>FtDateOfExpiry</td><td>Date_of_Expiry</td><td>Expiry date of the document</td></tr>
  <tr><td>FtDateOfIssue</td><td>Date_of_Issue</td><td>Issue date of the document</td></tr>
  <tr><td>FtDateOfBirth</td><td>Date_of_Birth</td><td>Date of birth</td></tr>
  <tr><td>FtPlaceOfBirth</td><td>Place_of_Birth</td><td>Place of birth</td></tr>
  <tr><td>FtPersonalNumber</td><td>Personal_Number</td><td>Personal number</td></tr>
  <tr><td>FtSurname</td><td>Surname</td><td>Surname</td></tr>
  <tr><td>FtGivenNames</td><td>Given_Names</td><td>Given name(s)</td></tr>
  <tr><td>FtMothersName</td><td>Mothers_Name</td><td>Mother's name</td></tr>
  <tr><td>FtNationality</td><td>Nationality</td><td>Nationality</td></tr>
  <tr><td>FtSex</td><td>Sex</td><td>Sex</td></tr>
  <tr><td>FtHeight</td><td>Height</td><td>Height</td></tr>
  <tr><td>FtWeight</td><td>Weight</td><td>Weight</td></tr>
  <tr><td>FtEyesColor</td><td>Eyes_Color</td><td>Eye color</td></tr>
  <tr><td>FtHairColor</td><td>Hair_Color</td><td>Hair color</td></tr>
  <tr><td>FtAddress</td><td>Address</td><td>Address</td></tr>
  <tr><td>FtDonor</td><td>Donor</td><td>Organ donor indicator</td></tr>
  <tr><td>FtSocialSecurityNumber</td><td>Social_Security_Number</td><td>Social security number</td></tr>
  <tr><td>FtDlClass</td><td>DL_Class</td><td>Driving licence classification code</td></tr>
  <tr><td>FtDlEndorsed</td><td>DL_Endorsed</td><td>Driving licenсe endorsement code</td></tr>
  <tr><td>FtDlRestrictionCode</td><td>DL_Restriction_Code</td><td>Driving licence restriction code</td></tr>
  <tr><td>FtDlUnder21Date</td><td>DL_Under_21_Date</td><td>Date of 21st birthday</td></tr>
  <tr><td>FtAuthority</td><td>Authority</td><td>Issuing authority</td></tr>
  <tr><td>FtSurnameAndGivenNames</td><td>Surname_And_Given_Names</td><td>Surname and given name(s)</td></tr>
  <tr><td>FtNationalityCode</td><td>Nationality_Code</td><td>Nationality code in compliance with ISO3166-1 standard (ICAO doc 9303)</td></tr>
  <tr><td>FtPassportNumber</td><td>Passport_Number</td><td>Passport number</td></tr>
  <tr><td>FtInvitationNumber</td><td>Invitation_Number</td><td>Invitation number</td></tr>
  <tr><td>FtVisaId</td><td>Visa_ID</td><td>Visa identification number</td></tr>
  <tr><td>FtVisaClass</td><td>Visa_Class</td><td>Visa class</td></tr>
  <tr><td>FtVisaSubClass</td><td>Visa_SubClass</td><td>Visa subclass</td></tr>
  <tr><td>FtMrzString1</td><td>MRZ_String1</td><td>Not used</td></tr>
  <tr><td>FtMrzString2</td><td>MRZ_String2</td><td>Not used</td></tr>
  <tr><td>FtMrzString3</td><td>MRZ_String3</td><td>Not used</td></tr>
  <tr><td>FtMrzType</td><td>MRZ_Type</td><td>MRZ type (ID-1 – 0, ID-2 – 1, ID-3 – 2)</td></tr>
  <tr><td>FtOptionalData</td><td>Optional_Data</td><td>Not used</td></tr>
  <tr><td>FtDocumentClassName</td><td>Document_Class_Name</td><td>Document class name</td></tr>
  <tr><td>FtIssuingStateName</td><td>Issuing_State_Name</td><td>Issuing state name</td></tr>
  <tr><td>FtPlaceOfIssue</td><td>Place_of_Issue</td><td>Place of issue</td></tr>
  <tr><td>FtDocumentNumberChecksum</td><td>Document_Number_Checksum</td><td>Checksum for document number</td></tr>
  <tr><td>FtDateOfBirthChecksum</td><td>Date_of_Birth_Checksum</td><td>Checksum for date of birth</td></tr>
  <tr><td>FtDateOfExpiryChecksum</td><td>Date_of_Expiry_Checksum</td><td>Checksum for date of expiry</td></tr>
  <tr><td>FtPersonalNumberChecksum</td><td>Personal_Number_Checksum</td><td>Checksum for personal number</td></tr>
  <tr><td>FtFinalChecksum</td><td>FinalChecksum</td><td>Final checksum (for the whole MRZ)</td></tr>
  <tr><td>FtPassportNumberChecksum</td><td>Passport_Number_Checksum</td><td>Checksum for passport number (for visas)</td></tr>
  <tr><td>FtInvitationNumberChecksum</td><td>Invitation_Number_Checksum</td><td>Checksum for invitation number (for visas)</td><tr>
  <tr><td>FtVisaIdChecksum</td><td>Visa_ID_Checksum</td><td>Checksum for visa identification number</td></tr>
  <tr><td>FtSurnameAndGivenNamesChecksum</td><td>Surname_And_Given_Names_Checksum</td><td>Checksum for surname + given name(s)</td></tr>
  <tr><td>FtVisaValidUntilChecksum</td><td>Visa_Valid_Until_Checksum</td><td>Checksum for visa expiry date</td></tr>
  <tr><td>FtOther</td><td>Other</td><td>Other information</td></tr>
  <tr><td>FtMrzStrings</td><td>MRZ_Strings</td><td>MRZ lines</td></tr>
  <tr><td>FtNameSuffix</td><td>Name_Suffix</td><td>Name suffix</td></tr>
  <tr><td>FtNamePrefix</td><td>Name_Prefix</td><td>Name prefix</td></tr>
  <tr><td>FtDateOfIssueChecksum</td><td>Date_of_Issue_Checksum</td><td>Checksum for date of issue</td></tr>
  <tr><td>FtDateOfIssueCheckDigit</td><td>Date_of_Issue_CheckDigit</td><td>Check digit for date of issue</td></tr>
  <tr><td>FtDocumentSeries</td><td>Document_Series</td><td>Document series</td></tr>
  <tr><td>FtRegCertRegNumber</td><td>RegCert_RegNumber</td><td>Serial number of registration certificate</td></tr>
  <tr><td>FtRegCertCarModel</td><td>RegCert_CarModel</td><td>Vehicle model</td></tr>
  <tr><td>FtRegCertCarColor</td><td>RegCert_CarColor</td><td>Vehicle color</td></tr>
  <tr><td>FtRegCertBodyNumber</td><td>RegCert_BodyNumber</td><td>Vehicle identification number (VIN)</td></tr>
  <tr><td>FtRegCertCarType</td><td>RegCert_CarType</td><td>Vehicle type</td></tr>
  <tr><td>FtRegCertMaxWeight</td><td>RegCert_MaxWeight</td><td>Permissible maximum weight</td></tr>
  <tr><td>FtRegCertWeight</td><td>Reg_Cert_Weight</td><td>Vehicle weight</td></tr>
  <tr><td>FtAddressArea</td><td>Address_Area</td><td>Address (area)</td></tr>
  <tr><td>FtAddressState</td><td>Address_State</td><td>Address (state)</td></tr>
  <tr><td>FtAddressBuilding</td><td>Address_Building</td><td>Address (building number)</td></tr>
  <tr><td>FtAddressHouse</td><td>Address_House</td><td>Address (house number)</td></tr>
  <tr><td>FtAddressFlat</td><td>Address_Flat</td><td>Address (flat number)</td></tr>
  <tr><td>FtPlaceOfRegistration</td><td>Place_of_Registration</td><td>Place of registration</td></tr>
  <tr><td>FtDateOfRegistration</td><td>Date_of_Registration</td><td>Date of registration</td></tr>
  <tr><td>FtResidentFrom</td><td>Resident_From</td><td>Resident from (date)</td></tr>
  <tr><td>FtResidentUntil</td><td>Resident_Until</td><td>Resident until (date)</td></tr>
  <tr><td>FtAuthorityCode</td><td>Authority_Code</td><td>Issuing authority code (for the passport of the Russian Federation)</td></tr>
  <tr><td>FtPlaceOfBirthArea</td><td>Place_of_Birth_Area</td><td>Place of birth (area)</td></tr>
  <tr><td>FtPlaceOfBirthStateCode</td><td>Place_of_Birth_StateCode</td><td>Place of birth (state code)</td></tr>
  <tr><td>FtAddressStreet</td><td>Address_Street</td><td>Address (street)</td></tr>
  <tr><td>FtAddressCity</td><td>Address_City</td><td>Address (city)</td></tr>
  <tr><td>FtAddressJurisdictionCode</td><td>Address_Jurisdiction_Code</td><td>Address (jurisdiction code)</td></tr>
  <tr><td>FtAddressPostalCode</td><td>Address_Postal_Code</td><td>Address (postal code)</td></tr>
  <tr><td>FtDocumentNumberCheckDigit</td><td>Document_Number_CheckDigit</td><td>Check digit for document number</td></tr>
  <tr><td>FtDateOfBirthCheckDigit</td><td>Date_of_Birth_CheckDigit</td><td>Check digit for date of birth</td></tr>
  <tr><td>FtDateOfExpiryCheckDigit</td><td>Date_of_Expiry_CheckDigit</td><td>Check digit for document expiry date</td></tr>
  <tr><td>FtPersonalNumberCheckDigit</td><td>Personal_Number_CheckDigit</td><td>Check digit for personal number</td></tr>
  <tr><td>FtFinalCheckDigit</td><td>FinalCheckDigit</td><td>Final check digit (for the whole MRZ)</td></tr>
  <tr><td>FtPassportNumberCheckDigit</td><td>Passport_Number_CheckDigit</td><td>Check digit for passport number (for visas)</td></tr>
  <tr><td>FtInvitationNumberCheckDigit</td><td>Invitation_Number_CheckDigit</td><td>Check digit for invitation number (for visas)</td></tr>
  <tr><td>FtVisaIdCheckDigit</td><td>Visa_ID_CheckDigit</td><td>Check digit for visa number</td></tr>
  <tr><td>FtSurnameAndGivenNamesCheckDigit</td><td>Surname_And_Given_Names_CheckDigit</td><td>Check digit for surname and given name(s)</td></tr>
  <tr><td>FtVisaValidUntilCheckDigit</td><td>Visa_Valid_Until_CheckDigit</td><td>Check digit for visa expiry date</td></tr>
  <tr><td>FtPermitDlClass</td><td>Permit_DL_Class</td><td>Permit type</td></tr>
  <tr><td>FtPermitDateOfExpiry</td><td>Permit_Date_of_Expiry</td><td>Permit expiry date</td></tr>
  <tr><td>FtPermitIdentifier</td><td>Permit_Identifier</td><td>Permit identifier</td></tr>
  <tr><td>FtPermitDateOfIssue</td><td>Permit_Date_of_Issue</td><td>Permit issue date</td></tr>
  <tr><td>FtPermitRestrictionCode</td><td>Permit_Restriction_Code</td><td>Driving permit restriction code</td></tr>
  <tr><td>FtPermitEndorsed</td><td>Permit_Endorsed</td><td>Driving permit endorsement code</td></tr>
  <tr><td>FtIssueTimestamp</td><td>Issue_Timestamp</td><td>A line used for document validation in accordance with the database</td></tr>
  <tr><td>FtNumberOfDuplicates</td><td>Number_of_Duplicates</td><td>Number of duplicates</td></tr>
  <tr><td>FtMedicalIndicatorCodes</td><td>Medical_Indicator_Codes</td><td>Medical indicator/code</td></tr>
  <tr><td>FtNonResidentIndicator</td><td>Non_Resident_Indicator</td><td>Indicator showing that the documentholder is a non-resident</td></tr>
  <tr><td>FtVisaType</td><td>Visa_Type</td><td>Visa type</td></tr>
  <tr><td>FtVisaValidFrom</td><td>Visa_Valid_From</td><td>The earliest date from which the visa is valid</td></tr>
  <tr><td>FtVisaValidUntil</td><td>Visa_Valid_Until</td><td>The date until which the visa is valid</td></tr>
  <tr><td>FtDurationOfStay</td><td>Duration_of_Stay</td><td>Duration of stay (in days) granted by the visa</td></tr>
  <tr><td>FtNumberOfEntries</td><td>Number_of_Entries</td><td>Number of entries granted by the visa</td></tr>
  <tr><td>FtDay</td><td>Day</td><td>Day in the date</td></tr>
  <tr><td>FtMonth</td><td>Month</td><td>Month in the date</td></tr>
  <tr><td>FtYear</td><td>Year</td><td>Year in the date</td></tr>
  <tr><td>FtUniqueCustomerIdentifier</td><td>Unique_Customer_Identifier</td><td>Identification number</td></tr>
  <tr><td>FtCommercialVehicleCodes</td><td>Commercial_Vehicle_Codes</td><td>Commercial vehicle code</td></tr>
  <tr><td>FtAkaDateOfBirth</td><td>AKA_Date_of_Birth</td><td>Also known as (date of birth)</td></tr>
  <tr><td>FtAkaSocialSecurityNumber</td><td>AKA_Social_Security_Number</td><td>Also known as (social security number)</td></tr>
  <tr><td>FtAkaSurname</td><td>AKA_Surname</td><td>Also known as (surname)</td></tr>
  <tr><td>FtAkaGivenNames</td><td>AKA_Given_Names</td><td>Also known as (given names)</td></tr>
  <tr><td>FtAkaNameSuffix</td><td>AKA_Name_Suffix</td><td>Also known as (suffix name)</td></tr>
  <tr><td>FtAkaNamePrefix</td><td>AKA_Name_Prefix</td><td>Also known as (prefix name)</td></tr>
  <tr><td>FtMailingAddressStreet</td><td>Mailing_Address_Street</td><td>Mailing address (street)</td></tr>
  <tr><td>FtMailingAddressCity</td><td>Mailing_Address_City</td><td>Mailing address (city)</td></tr>
  <tr><td>FtMailingAddressJurisdictionCode</td><td>Mailing_Address_Jurisdiction_Code</td><td>Mailing address (jurisdiction code)</td></tr>
  <tr><td>FtMailingAddressPostalCode</td><td>Mailing_Address_Postal_Code</td><td>Mailing address (postal code)</td></tr>
  <tr><td>FtAuditInformation</td><td>Audit_Information</td><td>A number which is used for driving licence validation</td></tr>
  <tr><td>FtInventoryNumber</td><td>Inventory_Number</td><td>Inventory control number</td></tr>
  <tr><td>FtRaceEthnicity</td><td>Race_Ethnicity</td><td>Race/ethnicity</td></tr>
  <tr><td>FtJurisdictionVehicleClass</td><td>Jurisdiction_Vehicle_Class</td><td>Jurisdiction vehicle class</td></tr>
  <tr><td>FtJurisdictionEndorsementCode</td><td>Jurisdiction_Endorsement_Code</td><td>Jurisdiction endorsement code</td></tr>
  <tr><td>FtJurisdictionRestrictionCode</td><td>Jurisdiction_Restriction_Code</td><td>Jurisdiction restriction code</td></tr>
  <tr><td>FtFamilyName</td><td>Family_Name</td><td>Surname and (or) given name(s) at birth</td></tr>
  <tr><td>FtGivenNamesRus</td><td>Given_Names_RUS</td><td>Given name(s) (Russian transcription)</td></tr>
  <tr><td>FtVisaIdRus</td><td>Visa_ID_RUS</td><td>Visa ID (Russian transcription)</td></tr>
  <tr><td>FtFathersName</td><td>Fathers_Name</td><td>Father’s name/patronymic</td></tr>
  <tr><td>FtFathersNameRus</td><td>Fathers_Name_RUS</td><td>Father’s name/patronymic (Russian transcription)</td></tr>
  <tr><td>FtSurnameAndGivenNamesRus</td><td>Surname_And_Given_Names_RUS</td><td>Surname and given name(s) (Russian transcription)</td></tr>
  <tr><td>FtPlaceOfBirthRus</td><td>Place_Of_Birth_RUS</td><td>Place of birth (Russian transcription)</td></tr>
  <tr><td>FtAuthorityRus</td><td>Authority_RUS</td><td>Document issuing authority (Russian transcription)</td></tr>
  <tr><td>FtIssuingStateCodeNumeric</td><td>Issuing_State_Code_Numeric</td><td>Numeric issuing state code in compliance with ISO 3166-1 standard</td></tr>
  <tr><td>FtNationalityCodeNumeric</td><td>Nationality_Code_Numeric</td><td>Numeric nationality code in compliance with ISO 3166-1 standard</td></tr>
  <tr><td>FtEnginePower</td><td>Engine_Power</td><td>Engine power</td></tr>
  <tr><td>FtEngineVolume</td><td>Engine_Volume</td><td>Engine capacity</td></tr>
  <tr><td>FtChassisNumber</td><td>Chassis_Number</td><td>Chassis number</td></tr>
  <tr><td>FtEngineNumber</td><td>Engine_Number</td><td>Engine number</td></tr>
  <tr><td>FtEngineModel</td><td>Engine_Model</td><td>Engine model</td></tr>
  <tr><td>FtVehicleCategory</td><td>Vehicle_Category</td><td>Vehicle category</td></tr>
  <tr><td>FtIdentityCardNumber</td><td>Identity_Card_Number</td><td>Identity card number</td></tr>
  <tr><td>FtControlNo</td><td>Control_No</td><td>Control number</td></tr>
  <tr><td>FtParrentsGivenNames</td><td>Parrent_s_Given_Names</td><td>Parents' given names</td></tr>
  <tr><td>FtSecondSurname</td><td>Second_Surname</td><td>Second surname</td></tr>
  <tr><td>FtMiddleName</td><td>Middle_Name</td><td>Second name</td></tr>
  <tr><td>FtRegCertVin</td><td>RegCert_VIN</td><td>Vehicle identification number</td></tr>
  <tr><td>FtRegCertVinCheckDigit</td><td>RegCert_VIN_CheckDigit</td><td>Check digit for vehicle identification number</td></tr>
  <tr><td>FtRegCertVinChecksum</td><td>RegCert_VIN_Checksum</td><td>Checksum for vehicle identification number</td></tr>
  <tr><td>FtLine1CheckDigit</td><td>Line1_CheckDigit</td><td>Check digit for the first MRZ line</td></tr>
  <tr><td>FtLine2CheckDigit</td><td>Line2_CheckDigit</td><td>Check digit for the second MRZ line</td></tr>
  <tr><td>FtLine3CheckDigit</td><td>Line3_CheckDigit</td><td>Check digit for the third MRZ line</td></tr>
  <tr><td>FtLine1Checksum</td><td>Line1_Checksum</td><td>Checksum for the first MRZ line</td></tr>
  <tr><td>FtLine2Checksum</td><td>Line2_Checksum</td><td>Checksum for the second MRZ line</td></tr>
  <tr><td>FtLine3Checksum</td><td>Line3_Checksum</td><td>Checksum for the third MRZ line</td></tr>
  <tr><td>FtRegCertRegNumberCheckDigit</td><td>RegCert_RegNumber_CheckDigit</td><td>Check digit for vehicle registration number</td></tr>
  <tr><td>FtRegCertRegNumberChecksum</td><td>RegCert_RegNumber_Checksum</td><td>Check sum for vehicle registration number</td></tr>
  <tr><td>FtRegCertVehicleItsCode</td><td>RegCert_Vehicle_ITS_Code</td><td>Vehicle code according to ITS (IntelligentTransportation Systems )</td></tr>
  <tr><td>FtCardAccessNumber</td><td>Card_Access_Number</td><td>Access number for RFID chip</td></tr>
  <tr><td>FtMaritalStatus</td><td>Marital_Status</td><td>Marital status</td></tr>
  <tr><td>FtCompanyName</td><td>Company_Name</td><td>Company name</td></tr>
  <tr><td>FtSpecialNotes</td><td>Special_Notes</td><td>Special notes</td></tr>
  <tr><td>FtSurnameOfSpose</td><td>Surname_of_Spose</td><td>Surname of spouse</td></tr>
  <tr><td>FtTrackingNumber</td><td>Tracking_Number</td><td>Number for checking document status</td></tr>
  <tr><td>FtBookletNumber</td><td>Booklet_Number</td><td>Booklet number</td></tr>
  <tr><td>FtChildren</td><td>Children</td><td>Children</td></tr>
  <tr><td>FtCopy</td><td>Copy</td><td>Copy number</td></tr>
  <tr><td>FtSerialNumber</td><td>Serial_Number</td><td>Serial number</td></tr>
  <tr><td>FtDossierNumber</td><td>Dossier_Number</td><td>Dossier number</td></tr>
  <tr><td>FtAkaSurnameAndGivenNames</td><td>AKA_Surname_And_Given_Names</td><td>Also known as (surname and given names)</td></tr>
  <tr><td>FtTerritorialValidity</td><td>Territorial_Validity</td><td>Territorial validity</td></tr>
  <tr><td>FtMrzStringsWithCorrectCheckSums</td><td>MRZ_Strings_With_Correct_CheckSums</td><td>MRZ with correct checksums</td></tr>
  <tr><td>FtDlCdlRestrictionCode</td><td>DL_CDL_Restriction_Code</td><td>Commercial driving license restriction code</td></tr>
  <tr><td>FtDlUnder18Date</td><td>DL_Under_18_Date</td><td>Date of 18th birthday</td></tr>
  <tr><td>FtDlRecordCreated</td><td>DL_Record_Created</td><td>Date of record creation</td></tr>
  <tr><td>FtDlDuplicateDate</td><td>DL_Duplicate_Date</td><td>Date of duplicate creation</td></tr>
  <tr><td>FtDlIssType</td><td>DL_Iss_Type</td><td>Type of issued driving license</td></tr>
  <tr><td>FtMilitaryBookNumber</td><td>Military_Book_Number</td><td>Military card number</td></tr>
  <tr><td>FtDestination</td><td>Destination</td><td>Destination</td></tr>
  <tr><td>FtBloodGroup</td><td>Blood_Group</td><td>Blood group</td></tr>
  <tr><td>FtSequenceNumber</td><td>Sequence_Number</td><td>Sequence number</td></tr>
  <tr><td>FtRegCertBodyType</td><td>RegCert_BodyType</td><td>Car body type</td></tr>
  <tr><td>FtRegCertCarMark</td><td>RegCert_CarMark</td><td>Car make</td></tr>
  <tr><td>FtTransactionNumber</td><td>Transaction_Number</td><td>Transaction number</td></tr>
  <tr><td>FtAge</td><td>Age</td><td>Age</td></tr>
  <tr><td>FtFolioNumber</td><td>Folio_Number</td><td>Folio number</td></tr>
  <tr><td>FtVoterKey</td><td>Voter_Key</td><td>Voter's identification number</td></tr>
  <tr><td>FtAddressMunicipality</td><td>Address_Municipality</td><td>Address (municipality)</td></tr>
  <tr><td>FtAddressLocation</td><td>Address_Location</td><td>Address (location)</td></tr>
  <tr><td>FtSection</td><td>Section</td><td>Section/sector</td></tr>
  <tr><td>FtOcrNumber</td><td>OCR_Number</td><td>OCR number</td></tr>
  <tr><td>FtFederalElections</td><td>Federal_Elections</td><td>Federal elections</td></tr>
  <tr><td>FtReferenceNumber</td><td>Reference_Number</td><td>Unique number</td></tr>
  <tr><td>FtOptionalDataChecksum</td><td>Optional_Data_Checksum</td><td>Checksum for optional data</td></tr>
  <tr><td>FtOptionalDataCheckDigit</td><td>Optional_Data_CheckDigit</td><td>Check digit for optional data</td></tr>
  <tr><td>FtVisaNumber</td><td>Visa_Number</td><td>Visa number</td></tr>
  <tr><td>FtVisaNumberChecksum</td><td>Visa_Number_Checksum</td><td>Checksum for visa number</td></tr>
  <tr><td>FtVisaNumberCheckDigit</td><td>Visa_Number_CheckDigit</td><td>Check digit for visa number</td></tr>
  <tr><td>FtVoter</td><td>Voter</td><td>Voter</td></tr>
  <tr><td>FtPreviousType</td><td>Previous_Type</td><td>Type/number of the previous document</td></tr>
  <tr><td>FtCurrentDate</td><td>CurrentDate</td><td>Current date</td></tr>
  <tr><td>FtStatusDateOfExpiry</td><td>Status_Date_of_Expiry</td><td>Status expiry date</td></tr>
  <tr><td>FtBanknoteNumber</td><td>Banknote_Number</td><td>Banknote number</td></tr>
  <tr><td>FtCscCode</td><td>CSC_Code</td><td>Customer Service Centre code</td></tr>
  <tr><td>FtArtisticName</td><td>Artistic_Name</td><td>Pseudonym</td></tr>
  <tr><td>FtAcademicTitle</td><td>Academic_Title</td><td>Academic title</td></tr>
  <tr><td>FtAddressCountry</td><td>Address_Country</td><td>Address (country)</td></tr>
  <tr><td>FtAddressZipcode</td><td>Address_Zipcode</td><td>Address (zip code)</td></tr>
  <tr><td>FtEIdResidencePermit1</td><td>eID_Residence_Permit1</td><td>Data on permanent residence permit 1(eID field)</td></tr>
  <tr><td>FtEIdResidencePermit2</td><td>eID_Residence_Permit2</td><td>Data on permanent residence permit 2(eID field)</td></tr>
  <tr><td>FtEIdPlaceOfBirthStreet</td><td>eID_PlaceOfBirth_Street</td><td>Place of birth: street (eID field)</td></tr>
  <tr><td>FtEIdPlaceOfBirthCity</td><td>eID_PlaceOfBirth_City</td><td>Place of birth: city (eID field)</td></tr>
  <tr><td>FtEIdPlaceOfBirthState</td><td>eID_PlaceOfBirth_State</td><td>Place of birth: state (eID field)</td></tr>
  <tr><td>FtEIdPlaceOfBirthCountry</td><td>eID_PlaceOfBirth_Country</td><td>Place of birth: country (eID field)</td></tr>
  <tr><td>FtEIdPlaceOfBirthZipcode</td><td>eID_PlaceOfBirth_Zipcode</td><td>Place of birth: zip code (eID field)</td></tr>
  <tr><td>FtCdlClass</td><td>CDL_Class</td><td>Commercial driving license class</td></tr>
  <tr><td>FtDlUnder19Date</td><td>DL_Under_19_Date</td><td>Date of 19th birthday</td></tr>
  <tr><td>FtWeightPounds</td><td>Weight_pounds</td><td>Weight (pounds)</td></tr>
  <tr><td>FtLimitedDurationDocumentIndicator</td><td>Limited_Duration_Document_Indicator</td><td>Indicator of document limited duration</td></tr>
  <tr><td>FtEndorsementExpirationDate</td><td>Endorsement_Expiration_Date</td><td>Endorsement expiry date</td></tr>
  <tr><td>FtRevisionDate</td><td>Revision_Date</td><td>Date of revision</td></tr>
  <tr><td>FtComplianceType</td><td>Compliance_Type</td><td>Type of compliance</td></tr>
  <tr><td>FtFamilyNameTruncation</td><td>Family_name_truncation</td><td>Family name truncation</td></tr>
  <tr><td>FtFirstNameTruncation</td><td>First_name_truncation</td><td>First name truncation</td></tr>
  <tr><td>FtMiddleNameTruncation</td><td>Middle_name_truncation</td><td>Middle name truncation</td></tr>
  <tr><td>FtExamDate</td><td>Exam_Date</td><td>Examination date</td></tr>
  <tr><td>FtOrganization</td><td>Organization</td><td>Organization</td></tr>
  <tr><td>FtDepartment</td><td>Department</td><td>Department</td></tr>
  <tr><td>FtPayGrade</td><td>Pay_Grade</td><td>Pay grade</td></tr>
  <tr><td>FtRank</td><td>Rank</td><td>Rank/status/title</td></tr>
  <tr><td>FtBenefitsNumber</td><td>Benefits_Number</td><td>Number that relates to benefit eligibility</td></tr>
  <tr><td>FtSponsorService</td><td>Sponsor_Service</td><td>Sponsor's service</td></tr>
  <tr><td>FtSponsorStatus</td><td>Sponsor_Status</td><td>Sponsor's status</td></tr>
  <tr><td>FtSponsor</td><td>Sponsor</td><td>Sponsor</td></tr>
  <tr><td>FtRelationship</td><td>Relationship</td><td>Relationship</td></tr>
  <tr><td>FtUscis</td><td>Uscis</td><td>Alien registration number issued by the U.S. Citizenship and Immigration Service</td></tr>
  <tr><td>FtCategory</td><td>Category</td><td>Category</td></tr>
  <tr><td>FtConditions</td><td>Conditions</td><td>Conditions</td></tr>
  <tr><td>FtIdentifier</td><td>Identifier</td><td>Identifier</td></tr>
  <tr><td>FtConfiguration</td><td>Configuration</td><td>Configuration</td></tr>
  <tr><td>FtDiscretionaryData</td><td>Discretionary_data</td><td>Discretionary data</td></tr>
  <tr><td>FtLine1OptionalData</td><td>Line1_Optional_Data</td><td>Optional data from MRZ Line 1</td></tr>
  <tr><td>FtLine2OptionalData</td><td>Line2_Optional_Data</td><td>Optional data from MRZ Line 2</td></tr>
  <tr><td>FtLine3OptionalData</td><td>Line3_Optional_Data</td><td>Optional data from MRZ Line 3</td></tr>
  <tr><td>FtEqvCode</td><td>EQV_Code</td><td>Equivalence value (security code)</td></tr>
  <tr><td>FtAltCode</td><td>ALT_Code</td><td>ALT сode</td></tr>
  <tr><td>FtBinaryCode</td><td>Binary_Code</td><td>Binary сode</td></tr>
  <tr><td>FtPseudoCode</td><td>Pseudo_Code</td><td>Pseudo-code</td></tr>
  <tr><td>FtFee</td><td>Fee</td><td>Fee</td></tr>
  <tr><td>FtStampNumber</td><td>Stamp_Number</td><td>Stamp number</td></tr>
  <tr><td>FtSbhSecurityoptions</td><td>SBH_SecurityOptions</td><td>Parameters of biometric data protection</td></tr>
  <tr><td>FtSbhIntegrityoptions</td><td>SBH_IntegrityOptions</td><td>Parameters of biometric data integrity</td></tr>
  <tr><td>FtDateOfCreation</td><td>Date_of_Creation</td><td>Date of creation of biometric data record</td></tr>
  <tr><td>FtValidityPeriod</td><td>Validity_Period</td><td>Term of validity biometric data record</td></tr>
  <tr><td>FtPatronHeaderVersion</td><td>Patron_Header_Version</td><td>Version of header of biometric data format owner</td></tr>
  <tr><td>FtBdbType</td><td>BDB_Type</td><td>Type of biometric data record</td></tr>
  <tr><td>FtBiometricType</td><td>Biometric_Type</td><td>Type of biometric data</td></tr>
  <tr><td>FtBiometricSubtype</td><td>Biometric_Subtype</td><td>Subtype of biometric data</td></tr>
  <tr><td>FtBiometricProductid</td><td>Biometric_ProductID</td><td>Identifier of biometric data</td></tr>
  <tr><td>FtBiometricFormatOwner</td><td>Biometric_Format_Owner</td><td>Identifier of biometric data format owner</td></tr>
  <tr><td>FtBiometricFormatType</td><td>Biometric_Format_Type</td><td>Biometric data format</td></tr>
  <tr><td>FtPhone</td><td>Phone</td><td>DO's phone number</td></tr>
  <tr><td>FtProfession</td><td>Profession</td><td>DO's profession</td></tr>
  <tr><td>FtTitle</td><td>Title</td><td>DO's title</td></tr>
  <tr><td>FtPersonalSummary</td><td>Personal_Summary</td><td>DO's personal summary data</td></tr>
  <tr><td>FtOtherValidId</td><td>Other_Valid_ID</td><td>Other valid identifier</td></tr>
  <tr><td>FtCustodyInfo</td><td>Custody_Info</td><td>Custody information</td></tr>
  <tr><td>FtOtherName</td><td>Other_Name</td><td>Other name</td></tr>
  <tr><td>FtObservations</td><td>Observations</td><td>Observations</td></tr>
  <tr><td>FtTax</td><td>Tax</td><td>Tax information</td></tr>
  <tr><td>FtDateOfPersonalization</td><td>Date_of_Personalization</td><td>Date of document personalization</td></tr>
  <tr><td>FtPersonalizationSn</td><td>Personalization_SN</td><td>Serial number of personalization</td></tr>
  <tr><td>FtOtherpersonName</td><td>OtherPerson_Name</td><td>Other person name</td></tr>
  <tr><td>FtPersontonotifyDateOfRecord</td><td>PersonToNotify_Date_of_Record</td><td>Date of record entry on persons to notify in case of </td></tr>
  <tr><td>FtPersontonotifyName</td><td>PersonToNotify_Name</td><td>Name of person to notify in case of emergency</td></tr>
  <tr><td>FtPersontonotifyPhone</td><td>PersonToNotify_Phone</td><td>Phone number of person to notify in case of emergency</td></tr>
  <tr><td>FtPersontonotifyAddress</td><td>PersonToNotify_Address</td><td>Address of person to notify in case of emergency</td></tr>
  <tr><td>FtDsCertificateIssuer</td><td>DS_Certificate_Issuer</td><td>Textual information about the DS-certificate issuer</td></tr>
  <tr><td>FtDsCertificateSubject</td><td>DS_Certificate_Subject</td><td>Textual information about the document issuer</td></tr>
  <tr><td>FtDsCertificateValidfrom</td><td>DS_Certificate_ValidFrom</td><td>Start date of the DS-certificate validity</td></tr>
  <tr><td>FtDsCertificateValidto</td><td>DS_Certificate_ValidTo</td><td>Expiration date of the DS-certificate</td></tr>
  <tr><td>FtVrcDataobjectEntry</td><td>VRC_DataObject_Entry</td><td>Vehicle category/restrictions/conditions from DG1 data group of eDL application</td></tr>
  <tr><td>FtTypeApprovalNumber</td><td>TypeApprovalNumber</td><td>Type approval number</td></tr>
  <tr><td>FtAdministrativeNumber</td><td>AdministrativeNumber</td><td>Administrative number</td></tr>
  <tr><td>FtDocumentDiscriminator</td><td>DocumentDiscriminator</td><td>Document discriminator</td></tr>
  <tr><td>FtDataDiscriminator</td><td>DataDiscriminator</td><td>Data discriminator</td></tr>
  <tr><td>FtIsoIssuerIdNumber</td><td>ISO_Issuer_ID_Number</td><td>ISO issuer ID number</td></tr>
  <tr><td>FtGnibNumber</td><td>GNIB_Number</td><td>Registration number issued by GardaNational Immigration Bureau</td></tr>
  <tr><td>FtDeptNumber</td><td>Dept_Number</td><td>Department number</td></tr>
  <tr><td>FtTelexCode</td><td>Telex_Code</td><td>Telegraph code</td></tr>
  <tr><td>FtAllergies</td><td>Allergies</td><td>Allergies</td></tr>
  <tr><td>FtSpCode</td><td>Sp_Code</td><td>Sp. code</td></tr>
  <tr><td>FtCourtCode</td><td>Court_Code</td><td>Code of restriction imposed by court</td></tr>
  <tr><td>FtCty</td><td>Cty</td><td>County code</td></tr>
  <tr><td>FtSponsorSsn</td><td>Sponsor_SSN</td><td>Sponsor's social security number</td></tr>
  <tr><td>FtDoDNumber</td><td>DoD_Number</td><td>Department of Defense identification number</td></tr>
  <tr><td>FtMcNoviceDate</td><td>MC_Novice_Date</td><td>Expiry date of Motorcycle status</td></tr>
  <tr><td>FtDufNumber</td><td>DUF_Number</td><td>DUF Number (a number that is assigned to everyone who applies for residence inNorway)</td></tr>
  <tr><td>FtAgy</td><td>Agy</td><td>Code of Philippine Land TransportationOffice Agency</td></tr>
  <tr><td>FtPnrCode</td><td>PNR_Code</td><td>Passenger name record (reservation code)</td></tr>
  <tr><td>FtFromAirportCode</td><td>From_Airport_Code</td><td>Code of the airport of departure</td></tr>
  <tr><td>FtToAirportCode</td><td>To_Airport_Code</td><td>Code of the airport of arrival</td></tr>
  <tr><td>FtFlightNumber</td><td>Flight_Number</td><td>Flight number</td></tr>
  <tr><td>FtDateOfFlight</td><td>Date_of_Flight</td><td>Date of flight</td></tr>
  <tr><td>FtSeatNumber</td><td>Seat_Number</td><td>Seat number</td></tr>
  <tr><td>FtDateOfIssueBoardingPass</td><td>Date_of_Issue_Boarding_Pass</td><td>Date of boarding pass issue</td></tr>
  <tr><td>FtCcwUntil</td><td>CCW_Until</td><td>Expiration date of Concealed CarryWeapon Permit</td></tr>
  <tr><td>FtReferenceNumberChecksum</td><td>Reference_Number_Checksum</td><td>Checksum for reference number</td></tr>
  <tr><td>FtReferenceNumberCheckDigit</td><td>Reference_Number_CheckDigit</td><td>Check digit for reference number</td></tr>
  <tr><td>FtRoomNumber</td><td>Room_Number</td><td>Room number</td></tr>
  <tr><td>FtReligion</td><td>Religion</td><td>Religion</td></tr>
  <tr><td>FtRemainderTerm</td><td>RemainderTerm</td><td>Months to expire</td></tr>
  <tr><td>FtElectronicTicketIndicator</td><td>Electronic_Ticket_Indicator</td><td>Electronic ticket indicator</td></tr>
  <tr><td>FtCompartmentCode</td><td>Compartment_Code</td><td>Compartment сode</td></tr>
  <tr><td>FtCheckInSequenceNumber</td><td>CheckIn_Sequence_Number</td><td>Check-in sequence number on a boarding pass</td></tr>
  <tr><td>FtAirlineDesignatorOfBoardingPassIssuer</td><td>Airline_Designator_of_boarding_pass_issuer</td><td>Code of the airline which issued the boarding pass</td></tr>
  <tr><td>FtAirlineNumericCode</td><td>Airline_Numeric_Code</td><td>Numeric airline code</td></tr>
  <tr><td>FtTicketNumber</td><td>Ticket_Number</td><td>Ticket number</td></tr>
  <tr><td>FtFrequentFlyerAirlineDesignator</td><td>Frequent_Flyer_Airline_Designator</td><td>Frequent flyer indicator</td></tr>
  <tr><td>FtFrequentFlyerNumber</td><td>Frequent_Flyer_Number</td><td>Frequent flyer number</td></tr>
  <tr><td>FtFreeBaggageAllowance</td><td>Free_Baggage_Allowance</td><td>Free baggage allowance</td></tr>
  <tr><td>FtPdf417Codec</td><td>PDF417Codec</td><td>Codec for PDF417</td></tr>
  <tr><td>FtIdentityCardNumberChecksum</td><td>Identity_Card_Number_Checksum</td><td>Checksum for identity card number</td></tr>
  <tr><td>FtIdentityCardNumberCheckDigit</td><td>Identity_Card_Number_CheckDigit</td><td>Check digit for identity card number</td></tr>
  <tr><td>FtVeteran</td><td>Veteran</td><td>Veteran</td></tr>
  <tr><td>FtDlClassCodeA1From</td><td>DLClassCode_A1_From</td><td>DL class code A1 valid from</td></tr>
  <tr><td>FtDlClassCodeA1To</td><td>DLClassCode_A1_To</td><td>DL class code A1 valid to</td></tr>
  <tr><td>FtDlClassCodeA1Notes</td><td>DLClassCode_A1_Notes</td><td>DL class code A1 valid notes</td></tr>
  <tr><td>FtDlClassCodeAFrom</td><td>DLClassCode_A_From</td><td>DL class code A valid from</td></tr>
  <tr><td>FtDlClassCodeATo</td><td>DLClassCode_A_To</td><td>DL class code A valid from</td></tr>
  <tr><td>FtDlClassCodeANotes</td><td>DLClassCode_A_Notes</td><td>DL class code A valid from</td></tr>
  <tr><td>FtDlClassCodeBFrom</td><td>DLClassCode_B_From</td><td>DL class code A valid from</td></tr>
  <tr><td>FtDlClassCodeBTo</td><td>DLClassCode_B_To</td><td>DL class code B valid from</td></tr>
  <tr><td>FtDlClassCodeBNotes</td><td>DLClassCode_B_Notes</td><td>DL class code B valid from</td></tr>
  <tr><td>FtDlClassCodeC1From</td><td>DLClassCode_C1_From</td><td>DL class code C1 valid from</td></tr>
  <tr><td>FtDlClassCodeC1To</td><td>DLClassCode_C1_To</td><td>DL class code C1 valid to</td></tr>
  <tr><td>FtDlClassCodeC1Notes</td><td>DLClassCode_C1_Notes</td><td>DL class code C1 valid notes</td></tr>
  <tr><td>FtDlClassCodeCFrom</td><td>DLClassCode_C_From</td><td>DL class code C valid from</td></tr>
  <tr><td>FtDlClassCodeCTo</td><td>DLClassCode_C_To</td><td>DL class code C valid to</td></tr>
  <tr><td>FtDlClassCodeCNotes</td><td>DLClassCode_C_Notes</td><td>DL class code C valid notes</td></tr>
  <tr><td>FtDlClassCodeD1From</td><td>DLClassCode_D1_From</td><td>DL class code D1 valid from</td></tr>
  <tr><td>FtDlClassCodeD1To</td><td>DLClassCode_D1_To</td><td>DL class code D1 valid to</td></tr>
  <tr><td>FtDlClassCodeD1Notes</td><td>DLClassCode_D1_Notes</td><td>DL class code D1 valid notes</td></tr>
  <tr><td>FtDlClassCodeDFrom</td><td>DLClassCode_D_From</td><td>DL class code D valid from</td></tr>
  <tr><td>FtDlClassCodeDTo</td><td>DLClassCode_D_To</td><td>DL class code D valid to</td></tr>
  <tr><td>FtDlClassCodeDNotes</td><td>DLClassCode_D_Notes</td><td>DL class code D valid notes</td></tr>
  <tr><td>FtDlClassCodeBEFrom</td><td>DLClassCode_BE_From</td><td>DL class code BE valid from</td></tr>
  <tr><td>FtDlClassCodeBETo</td><td>DLClassCode_BE_To</td><td>DL class code BE valid to</td></tr>
  <tr><td>FtDlClassCodeBENotes</td><td>DLClassCode_BE_Notes</td><td>DL class code BE valid notes</td></tr>
  <tr><td>FtDlClassCodeC1EFrom</td><td>DLClassCode_C1E_From</td><td>DL class code C1E valid from</td></tr>
  <tr><td>FtDlClassCodeC1ETo</td><td>DLClassCode_C1E_To</td><td>DL class code C1E valid to</td></tr>
  <tr><td>FtDlClassCodeC1ENotes</td><td>DLClassCode_C1E_Notes</td><td>DL class code C1E valid notes</td></tr>
  <tr><td>FtDlClassCodeCEFrom</td><td>DLClassCode_CE_From</td><td>DL class code CE valid from</td></tr>
  <tr><td>FtDlClassCodeCETo</td><td>DLClassCode_CE_To</td><td>DL class code CE valid to</td></tr>
  <tr><td>FtDlClassCodeCENotes</td><td>DLClassCode_CE_Notes</td><td>DL class code CE valid notes</td></tr>
  <tr><td>FtDlClassCodeD1EFrom</td><td>DLClassCode_D1E_From</td><td>DL class code D1E valid from</td></tr>
  <tr><td>FtDlClassCodeD1ETo</td><td>DLClassCode_D1E_To</td><td>DL class code D1E valid to</td></tr>
  <tr><td>FtDlClassCodeD1ENotes</td><td>DLClassCode_D1E_Notes</td><td>DL class code D1E valid notes</td></tr>
  <tr><td>FtDlClassCodeDEFrom</td><td>DLClassCode_DE_From</td><td>DL class code DE valid from</td></tr>
  <tr><td>FtDlClassCodeDETo</td><td>DLClassCode_DE_To</td><td>DL class code DE valid to</td></tr>
  <tr><td>FtDlClassCodeDENotes</td><td>DLClassCode_DE_Notes</td><td>DL class code DE valid notes</td></tr>
  <tr><td>FtDlClassCodeMFrom</td><td>DLClassCode_M_From</td><td>DL class code M valid from</td></tr>
  <tr><td>FtDlClassCodeMTo</td><td>DLClassCode_M_To</td><td>DL class code M valid to</td></tr>
  <tr><td>FtDlClassCodeMNotes</td><td>DLClassCode_M_Notes</td><td>DL class code M valid notes</td></tr>
  <tr><td>FtDlClassCodeLFrom</td><td>DLClassCode_L_From</td><td>DL class code L valid from</td></tr>
  <tr><td>FtDlClassCodeLTo</td><td>DLClassCode_L_To</td><td>DL class code L valid to</td></tr>
  <tr><td>FtDlClassCodeLNotes</td><td>DLClassCode_L_Notes</td><td>DL class code L valid notes</td></tr>
  <tr><td>FtDlClassCodeTFrom</td><td>DLClassCode_T_From</td><td>DL class code T valid from</td></tr>
  <tr><td>FtDlClassCodeTTo</td><td>DLClassCode_T_To</td><td>DL class code T valid to</td></tr>
  <tr><td>FtDlClassCodeTNotes</td><td>DLClassCode_T_Notes</td><td>DL class code T valid notes</td></tr>
  <tr><td>FtDlClassCodeAMFrom</td><td>DLClassCode_AM_From</td><td>DL class code AM valid from</td></tr>
  <tr><td>FtDlClassCodeAMTo</td><td>DLClassCode_AM_To</td><td>DL class code AM valid to</td></tr>
  <tr><td>FtDlClassCodeAMNotes</td><td>DLClassCode_AM_Notes</td><td>DL class code AM valid notes</td></tr>
  <tr><td>FtDlClassCodeA2From</td><td>DLClassCode_A2_From</td><td>DL class code A2 valid from</td></tr>
  <tr><td>FtDlClassCodeA2To</td><td>DLClassCode_A2_To</td><td>DL class code A2 valid to</td></tr>
  <tr><td>FtDlClassCodeA2Notes</td><td>DLClassCode_A2_Notes</td><td>DL class code A2 valid notes</td></tr>
  <tr><td>FtDlClassCodeB1From</td><td>DLClassCode_B1_From</td><td>DL class code B1 valid from</td></tr>
  <tr><td>FtDlClassCodeB1To</td><td>DLClassCode_B1_To</td><td>DL class code B1 valid to</td></tr>
  <tr><td>FtDlClassCodeB1Notes</td><td>DLClassCode_B1_Notes</td><td>DL class code B1 valid notes</td></tr>
  <tr><td>FtSurnameAtBirth</td><td>Surname_at_Birth</td><td>Surname at birth</td></tr>
  <tr><td>FtCivilStatus</td><td>Civil_Status</td><td>Civil status</td></tr>
  <tr><td>FtNumberOfSeats</td><td>Number_of_Seats</td><td>Number of seats</td></tr>
  <tr><td>FtNumberOfStandingPlaces</td><td>Number_of_Standing_Places</td><td>Number of standing places</td></tr>
  <tr><td>FtMaxSpeed</td><td>Max_Speed</td><td>Maximum speed</td></tr>
  <tr><td>FtFuelType</td><td>Fuel_Type</td><td>Fuel type</td></tr>
  <tr><td>FtEcEnvironmentalType</td><td>EC_Environmental_Type</td><td>Vehicle environmental type</td></tr>
  <tr><td>FtPowerWeightRatio</td><td>Power_Weight_Ratio</td><td>Power–to–weight ratio</td></tr>
  <tr><td>FtMaxMassOfTrailerBraked</td><td>Max_Mass_of_Trailer_Braked</td><td>Maximum weight of the trailer without brakes</td></tr>
  <tr><td>FtMaxMassOfTrailerUnbraked</td><td>Max_Mass_of_Trailer_Unbraked</td><td>Maximum weight of the trailer without brakes</td></tr>
  <tr><td>FtTransmissionType</td><td>Transmission_Type</td><td>Transmission type</td></tr>
  <tr><td>FtTrailerHitch</td><td>Trailer_Hitch</td><td>Trailer hitch</td></tr>
  <tr><td>FtAccompaniedBy</td><td>Accompanied_by</td><td>Accompanying person</td></tr>
  <tr><td>FtPoliceDistrict</td><td>Police_District</td><td>Police district</td></tr>
  <tr><td>FtFirstIssueDate</td><td>First_Issue_Date</td><td>Date of first issue</td></tr>
  <tr><td>FtPayloadCapacity</td><td>Payload_Capacity</td><td>Payload capacity</td></tr>
  <tr><td>FtNumberOfAxels</td><td>Number_of_Axels</td><td>Number of axels</td></tr>
  <tr><td>FtPermissibleAxleLoad</td><td>Permissible_Axle_Load</td><td>Permissible axle load</td></tr>
  <tr><td>FtPrecinct</td><td>Precinct</td><td>Precinct</td></tr>
  <tr><td>FtInvitedBy</td><td>Invited_by</td><td>Invited by</td></tr>
  <tr><td>FtPurposeOfEntry</td><td>Purpose_of_Entry</td><td>Purpose of entry</td></tr>
  <tr><td>FtSkinColor</td><td>Skin_Color</td><td>Skin color</td></tr>
  <tr><td>FtComplexion</td><td>Complexion</td><td>Complexion</td></tr>
  <tr><td>FtAirportFrom</td><td>Airport_From</td><td>Airport of departure</td></tr>
  <tr><td>FtAirportTo</td><td>Airport_To</td><td>Airport of arrival</td></tr>
  <tr><td>FtAirlineName</td><td>Airline_Name</td><td>Airline name</td></tr>
  <tr><td>FtAirlineNameFrequentFlyer</td><td>Airline_Name_Frequent_Flyer</td><td>A loyalty program offered by the airline to its customers who fly frequently</td></tr>
  <tr><td>FtLicenseNumber</td><td>License_Number</td><td>Licenсe number</td></tr>
  <tr><td>FtInTanks</td><td>In_Tanks</td><td>In tanks</td></tr>
  <tr><td>FtExeptInTanks</td><td>Exept_In_Tanks</td><td>Except in tanks</td></tr>
  <tr><td>FtFastTrack</td><td>Fast_Track</td><td>Passenger using the Fast Track service in the airport</td></tr>
  <tr><td>FtOwner</td><td>Owner</td><td>Owner</td></tr>
  <tr><td>FtMrzStringsIcaoRfid</td><td>MRZ_Strings_ICAO_RFID</td><td>MRZ strings from ICAO RFID</td></tr>
  <tr><td>FtNumberOfCardIssuance</td><td>Number_of_Card_Issuance</td><td>The number of times a card with this number has been issued</td></tr>
  <tr><td>FtNumberOfCardIssuanceChecksum</td><td>Number_of_Card_Issuance_Checksum</td><td>Number of card issuance checksum</td></tr>
  <tr><td>FtNumberOfCardIssuanceCheckDigit</td><td>Number_of_Card_Issuance_CheckDigit</td><td>Number of card issuance check digit</td></tr>
  <tr><td>FtCenturyDateOfBirth</td><td>Century_Date_of_Birth</td><td>Century of birth</td></tr>
  <tr><td>FtDlClasscodeA3From</td><td>DLClassCode_A3_From</td><td>DL class code A3 valid from</td></tr>
  <tr><td>FtDlClasscodeA3To</td><td>DLClassCode_A3_To</td><td>DL class codeA3 valid to</td></tr>
  <tr><td>FtDlClasscodeA3Notes</td><td>DLClassCode_A3_Notes</td><td>DL class code A3 notes</td></tr>
  <tr><td>FtDlClasscodeC2From</td><td>DLClassCode_C2_From</td><td>DL class code C2 valid from</td></tr>
  <tr><td>FtDlClasscodeC2To</td><td>DLClassCode_C2_To</td><td>DL class code C2 valid to</td></tr>
  <tr><td>FtDlClasscodeC2Notes</td><td>DLClassCode_C2_Notes</td><td>DL class code C2 valid notes</td></tr>
  <tr><td>FtDlClasscodeB2From</td><td>DLClassCode_B2_From</td><td>DL class code B2 valid from</td></tr>
  <tr><td>FtDlClasscodeB2To</td><td>DLClassCode_B2_To</td><td>DL class code B2 valid to</td></tr>
  <tr><td>FtDlClasscodeB2Notes</td><td>DLClassCode_B2_Notes</td><td>DL class code B2 valid notes</td></tr>
  <tr><td>FtDlClasscodeD2From</td><td>DLClassCode_D2_From</td><td>DL class code D2 valid from</td></tr>
  <tr><td>FtDlClasscodeD2To</td><td>DLClassCode_D2_To</td><td>DL class code D2 valid to</td></tr>
  <tr><td>FtDlClasscodeD2Notes</td><td>DLClassCode_D2_Notes</td><td>DL class code D2 valid notes</td></tr>
  <tr><td>FtDlClasscodeB2EFrom</td><td>DLClassCode_B2E_From</td><td>DL class code B2E valid from</td></tr>
  <tr><td>FtDlClasscodeB2ETo</td><td>DLClassCode_B2E_To</td><td>DL class code B2E valid to</td></tr>
  <tr><td>FtDlClasscodeB2ENotes</td><td>DLClassCode_B2E_Notes</td><td>DL class code B2E valid notes</td></tr>
  <tr><td>FtDlClasscodeGFrom</td><td>DLClassCode_G_From</td><td>DL class code G valid from</td></tr>
  <tr><td>FtDlClasscodeGTo</td><td>DLClassCode_G_To</td><td>DL class code G valid to</td></tr>
  <tr><td>FtDlClasscodeGNotes</td><td>DLClassCode_G_Notes</td><td>DL class code G valid notes</td></tr>
  <tr><td>FtDlClasscodeJFrom</td><td>DLClassCode_J_From</td><td>DL class code J valid from</td></tr>
  <tr><td>FtDlClasscodeJTo</td><td>DLClassCode_J_To</td><td>DL class code J valid to</td></tr>
  <tr><td>FtDlClasscodeJNotes</td><td>DLClassCode_J_Notes</td><td>DL class code J valid notes</td></tr>
  <tr><td>FtDlClasscodeLCFrom</td><td>DLClassCode_LC_From</td><td>DL class code LC valid from</td></tr>
  <tr><td>FtDlClasscodeLCTo</td><td>DLClassCode_LC_To</td><td>DL class code LC valid to</td></tr>
  <tr><td>FtDlClasscodeLCNotes</td><td>DLClassCode_LC_Notes</td><td>DL class code LC valid notes</td></tr>
  <tr><td>FtBankcardnumber</td><td>BankCardNumber</td><td>Bank card number</td></tr>
  <tr><td>FtBankcardvalidthru</td><td>BankCardValidThru</td><td>Bank card validity</td></tr>
  <tr><td>FtTaxNumber</td><td>TaxNumber</td><td>Tax number</td></tr>
  <tr><td>FtHealthNumber</td><td>HealthNumber</td><td>Health insurance number</td></tr>
  <tr><td>FtGrandfathername</td><td>GrandfatherName</td><td>Grandfather name</td></tr>
  <tr><td>FtSelecteeIndicator</td><td>Selectee_Indicator</td><td>Selectee indicator</td></tr>
  <tr><td>FtMotherSurname</td><td>Mother_Surname</td><td>Mother surname</td></tr>
  <tr><td>FtMotherGivenname</td><td>Mother_GivenName</td><td>Mother given name</td></tr>
  <tr><td>FtFatherSurname</td><td>Father_Surname</td><td>Father surname</td></tr>
  <tr><td>FtFatherGivenname</td><td>Father_GivenName</td><td>Father given name</td></tr>
  <tr><td>FtMotherDateofbirth</td><td>Mother_DateOfBirth</td><td>Mother's date of birth</td></tr>
  <tr><td>FtFatherDateofbirth</td><td>Father_DateOfBirth</td><td>Father's date of birth</td></tr>
  <tr><td>FtMotherPersonalnumber</td><td>Mother_PersonalNumber</td><td>Mother's personal number</td></tr>
  <tr><td>FtFatherPersonalnumber</td><td>Father_PersonalNumber</td><td>Father personal number</td></tr>
  <tr><td>FtMotherPlaceofbirth</td><td>Mother_PlaceOfBirth</td><td>Mother's place of birth</td></tr>
  <tr><td>FtFatherPlaceofbirth</td><td>Father_PlaceOfBirth</td><td>Father's place of birth</td></tr>
  <tr><td>FtMotherCountryofbirth</td><td>Mother_CountryOfBirth</td><td>Mother's country of birth</td></tr>
  <tr><td>FtFatherCountryofbirth</td><td>Father_CountryOfBirth</td><td>Father's country of birth</td></tr>
</table>