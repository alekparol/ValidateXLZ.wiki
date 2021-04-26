# Introduction

Validation of an xlz files is a very important daily routine in the loc engineer’s work. An xlz file's structure from the conversion (xlz file's life beginning) to the back conversion (xlz file's life end) is under the risk of spoiling. The file structure isn’t particularly complex, as it is obligatory for the xlz file to contain at least two files:

* content.xlf, storing all segments which will be translated in the process;
* skeleton.skl, storing all the information necessary to recreate file’s original structure after the translation.

Sometimes there is also source file stored within it. But basically the xlz file are content.xlf and skeleton.skl files zipped into one folder and renamed into .xlz extension. 
What is the localization path for such file?
1.	[Optional] Preprocess - to fix all the issues (or prepare the file according to the client’s idea) before conversion. 
2.	[Mandatory] Conversion - to standardize all the files into one format, easy to manage for translators. 
3.	[Optional] Xlz Adjustment - o fix all the issues (or prepare the file according to the client’s idea) after conversion. 
4.	[Mandatory] Translation Process - processing the file by human or machine to provide for each source segment, a corresponding target translation. Translation is a function, which means that translation can be well described using mathematical means. Of course within the process of translation there could be complex operations involved - such as client’s review, editing, machine translation steps. 
5.	[Mandatory] Updating TM - updating the Translation Memory with the most recent version of translation for the future translations to be cheaper and faster. 
6.	[Mandatory] Propagate - copying the translation from the segment marked as a “master segment” and paste it into each untranslated segments, that were locked as a repetitions of the “master segment”. Just to fill whole file with the provided translation. 
7.	[Mandatory] Back Conversion - changing the format of the translated file into the format of the file that came from the client. 
8.	[Optional] Postprocess - ensure that not only the file format is consistent with the source but also its content. That is: 
1.	if the file is valid according to the standard of its extension;
2.	if all the parts that meant to be translated were indeed translated in the process;
3.	if the structure of the file is the same as source’s.
The whole process of life of an xlz file is full of potential risk of changing its structure, although simple. The whole translation process involves a lot of operation within the TMS, communication with other systems and possibility of human errors. Thus the issue of changing XLZ’s structure, which should not be present often, is regular for some client’s or some workflows. 
What are the causes?
•	Machine Translation
•	Human Error
•	Communication with external system
•	Workflow’s logic issue 
What are the results? 
Mostly xlz file is invalid due to the fact that content.xlf file is invalid. And this possibility we will cover here, as no known for me tool, nor step involves a change of the skeleton.skl.
Why? Because in the content.xlf translation is actually stored and the structure of the translatable segments is there. Thus, on each translation step only content.xlf file is modified, not skeleton.skl.
So what are the most common issues with xliff validity? 
Firstly, let’s check how the xliff file looks really. You can check how this is described according to the official Xliff 1.0 documentation here. The example of the file from the actual production task looks as follows:
<?xml version="1.0" encoding="utf-8" standalone="no" ?>
<!DOCTYPE xliff PUBLIC "-//XLIFF//DTD XLIFF//EN" "http://www.oasis-open.org/committees/xliff/documents/xliff.dtd">
<xliff version="1.1" xmlns:logoport="urn:logoport:xliffeditor:xliff-extras:1.0">
	<file datatype="x-text" date="2020-05-19" logoport:revision-tracking="off" original="C:\Users\kacper.slodzinski\Desktop\Eng\Tasks\SmartEquip\2020_05_19\analysis\FE_en_US.json" source-language="en-us" target-language="ja-jp">
		<header>
			<skl>
				<external-file href="skeleton.skl"/>
			</skl>
			<tool tool-id="http://www.lionbridge.com/logoport/2005" tool-name="Logoport Generic sgml2xliff" tool-version="0.4">
				<logoport:sourceinfo>
					<logoport:source-encoding>utf-8</logoport:source-encoding>
				</logoport:sourceinfo>
			</tool>
		</header>
		<body>
			<logoport:splitinfo file="C:\Users\kacper.slodzinski\Desktop\Eng\Tasks\SmartEquip\2020_05_20\FE_en_US.json.xlz" file_number="1" id="2304326140" method="segments" total_files="2"/>
			<trans-unit id="1" translate="no">
				<source>#</source>
			</trans-unit>
			<trans-unit id="2" translate="yes">
				<source>Cart</source>
				<target logoport:matchpercent="0" state="translated">カート</target>
			</trans-unit>
			<trans-unit id="3" translate="yes">
				<source>Ordering</source>
				<target logoport:matchpercent="0" state="translated">注文</target>
			</trans-unit>
			<trans-unit id="4" translate="yes">
				<source>Account Login</source>
				<target logoport:matchpercent="51" state="translated" state-qualifier="fuzzy-match">アカウント ログイン</target>
			</trans-unit>
			<trans-unit id="5" translate="yes">
				<source>Username</source>
				<target logoport:matchpercent="95" state="translated" state-qualifier="fuzzy-match">ユーザー名</target>
			</trans-unit>
			<trans-unit id="6" translate="yes">
				<source>Password</source>
				<target logoport:matchpercent="95" state="translated" state-qualifier="fuzzy-match">パスワード</target>
			</trans-unit>
			<trans-unit id="7" translate="yes">
				<source>Language</source>
				<target logoport:matchpercent="95" state="translated" state-qualifier="fuzzy-match">言語</target>
			</trans-unit>
			<trans-unit id="8" translate="yes">
				<source>Company</source>
				<target logoport:matchpercent="95" state="translated" state-qualifier="fuzzy-match">会社</target>
			</trans-unit>
			<trans-unit id="9" translate="yes">
				<source>Fleet ERP Settings may override your language selection</source>
				<target logoport:matchpercent="0" state="translated">フリートERPの設定は、言語の選択を上書きすることができます</target>
			</trans-unit>
From the theoretical side of this issue, we know that, the xliff file has to be consistent with the xliff specification in a respect to the specific version of the standard. This is of course possible to check, but too complex and too far from the reality and the usage. As the file which is provided after conversion step, is 98% valid and if not, this is not our case to investigate as this is strictly TW Tools release issue and we are simply not responsible for testing our tools in a meticulous manner. 
In the practical aspect of the xliff validity, we know that 99% of all xlz errors that we find are based on bugs in the trans-unit nodes. As trans-unit nodes stores the translation into which translator’s have the access to and which is updating during the translation process. 
Then. There are two types of trans-unit errors basing on the value of the translate attribute. We will cover them all below. 
1.	We know, that each trans-unit node which contains attribute translate of value no (in short: traslate = ”no”) should possess: 
1.	id attribute with nonempty value (according to the standard). 
2.	Non-null source child node. 
3.	Non-empty source child node, containing the content for “translation”.
4.	Null target child node (in short - there should be no such node as a child).
2.	We know, that each trans-unit node which contains attribute translate of value yes (in short: traslate = ”yes”) 
1.	id attribute with nonempty value (according to the standard). 
2.	Non-null source child node. 
3.	Non-empty source child node, containing the content for translation.
4.	Non-null target child node. 
5.	Non-empty target child node, containing the translated content. And moreover the content of the target node should possess:
1.	The same number of tags as source.
2.	The same list of tags as list of tags from source node.
3.	In case of language pair in which both languages are basically different (for example this is not a case for en-us → en-ca), then the text of the target node should be different that the text from the source. 
What has been done to prevent such horrible things? 
I (Alek), created a script which uses my private xlz library with some additional functions. To be exact, I created one script and one script condition. Both of them are based on the same programmatic basis. But there were some requirements for the specific client’s and workflows:
Air Products - as a client send us a lot of jobs for pure machine translation. The workflow consisted of four engineering steps - two on preprocess and two on the postprocess. One of preprocess step was before convertion to xlz, second after it. Analogously, postprocess steps were placed before and after back conversion. 
In cases when multiple jobs were send by the client, each job generated a lot of work on the engineering side. Thus, we thought about the script to automate this process. Before back conversion xlz file on the engineering step is checked for validity. If the file is not valid, then the engineer is fixing the issues. The script condition which checks all the conditions listed 1.a - 2.e.III enables to automate the process. If all conditions are fulfilled then the script returns false and it could be integrated with the workflow in the manner that engineering step is conditional step, triggered only in script condition returned false. 
Common Base
Both scripts are based upon my private library that models in a simple way the most important side of the xlz file structure and enables to simply process it. The library consists of two parts:
1.	classes that models xlz file elements (folder Functions).
2.	static classes containing functions that we use (folder Xlz).
Lets start with the Xlz file classes. The folder structure appears as follows, where (n) represents nesting level of the given directory, and *{n} represents the nesting level of a given class file.
(1) Xlz Directory 
 *  Xlz.cs
  (2) Skl Directory
   ** Skl.cs
  (2) Xlf Directory
   ** Xlf.cs
    (3) Xlf Elements Directory  
    *** TransUnit.cs
      (4) TransUnit Elements Directory 
     **** Source.cs
     **** Target.cs
NOTES: 
1.	If a property’s or a method’s name starts with “Is”, then it should return a logical value evaluated for the statement symbolised by the rest of the name.
2.	If a “Is” property/method returns an integer value, then it is a result that Classical Propositional Logic is not taken into account, but one of Łukasiewicz’s systems of threevalued logic. In such case 1 stands for true, 0 stands for false and -1 stands for undetermined state.
XLZ 
•	Xlz class models most fundamental properties and methods for processing xlz file. Here we will cover all of that. In a nutshell, xlz object is initialized with a string value of a xlz file location. Then the file is opened as a zip file and content.xlf and skeleton.skl files are loaded as a XmlDocument objects (this enables us to use XPath expressions). The class also allows us to change the content.xlf and skeleton.skl documents in any way and then save the updated files within updated xlz file. 
o	Fields that are initialized when a constructor is called:
	protected string xlzFilePath;
stores path to the xlz file. 
	protected XmlDocument xlfDocument;
stores content.xlf as a XmlDocument object. 
	protected XmlDocument sklDocument;
stores skeleton.skl as a XmlDocument.
o	Properties:
	public XmlDocument ContentXlf
Gets and sets XmlDocument representing loaded content.xlf file.
	public XmlDocument SkeletonSkl
Gets and sets XmlDocument representing loaded skeleton.skl file.
o	Methods: 
	public void SaveXlz(string newXlzFilePath)
Opens Xlz file as a zip archive in a update mode and overwrites content.xlf and skeleton.skl with actual values of the class fields. Updated file is saved in the provides path in the string variable newXlzFilePath
	public void SaveXlz()
Opens Xlz file as a zip archive in a update mode and overwrites content.xlf and skeleton.skl with actual values of the class fields. Updated file is saved in the original file path for the xlz file. 
o	Constructors: 
	public Xlz()
An empty constructor. 
	public Xlz(string xlzFilePath)
Creates an Xlz object with xlzFilePath as passed. Then xlz file is opened as a zip archive and content.xlf and skeleton.skl are saved to corresponding string fields.
XmlDocument objects are initialized basing on those string values.
•	Xlf class models most fundamental properties and methods for processing xlz file. Here we will cover all of that. In a nutshell, xliff object is initialized with a XmlDocument object representing xliff file. 
o	Fields that are initialized when a constructor is called:
	protected XmlDocument xlfDocument;
stores xliff file as a XmlDocument object.
o	Properties:
	public List<XmlNode> TransUnitNodes
Gets a list of XmlNode objects that are trans-unit nodes.
o	Constructors: 
	public Xlf()
An empty constructor. 
	public Xlf(XmlDocument xlfDocument)
Creates an Xlf object with xlfDocument as passed.
•	Skl class is empty for now as we don’t need to implement it yet.
•	TransUnit class models most fundamental properties and methods for processing trans-unit as a XmlNode. Here we will cover all of that. In a nutshell, trans-unit object is initialized with a XmlNode object representing given trans-unit node. 
o	Fields that are initialized when a constructor is called:
	protected XmlNode transUnitNode
stores trans-unit node as a XmlNode object.
o	Properties:
	public bool IsNull
Gets a boolean value representing value of the statement that a given TransUnit instance is null.
	public string Id
Gets a string value of the id attribute which is obligatory for trans-unit according to Xliff 1.0, 1.1 and 1.2 documentations.
	public int IsTranslatable
Gets an integer value representing Łukasiewicz’s three valued logic for the value of an xml attribute trasnlate. If a given trans-unit node contains such attribute, then the value 0 or 1 are returned (corresponding values “no” and “yes”). If it does not contains this attribute (for whatever reason), then -1 is returned. 
	public XmlNode Source
Gets XmlNoderepresenting trans-unit’s child “source” node.
	public XmlNode Target
Gets XmlNoderepresenting trans-unit’s child “target” node.
o	Constructors: 
	public TransUnit()
An empty constructor. 
	public TransUnit(XmlNode transUnitNode)
Creates an TransUnit object with XmlNode as passed.
•	Source/Target classes model most fundamental properties and methods for processing source and target nodes as a XmlNode. Here we will cover all of that as both classes have the same implementation. In a nutshell, object is initialized with a XmlNode object representing given source or target node. 
o	Fields that are initialized when a constructor is called:
	protected XmlNode sourceNode; / protected XmlNode targetNode;
stores source/target node as a XmlNode object.
o	Properties:
	public bool IsNull
Gets a boolean value representing value of the statement that a given Source / Target instance is null.
	public int IsEmpty
Gets an integer value representing Łukasiewicz’s three valued logic for the value of an xml’s property InnerXml. If a given source/target node contains exists, then the value 0 or 1 are returned (corresponding values “no” and “yes”). If it is null, then -1 is returned. 
	public string Value
Gets stringrepresenting source’s/target’s inner xml.
	public List<string> InnerTags
Gets List<string> representing source’s/target’s list of tags. 
	public List<string> InnerText
	Gets List<string> representing source’s/target’s list of text (without tags). 
o	Constructors: 
	public Source() / public Target()
An empty constructor. 
	public source(XmlNode sourceNode) / public Target(XmlNode targetNode)
Creates an Source/Target object with XmlNode as passed.
FUNCTIONS 
•	FileFunctions is a static class containing a functions for loading and saving the files using string values or XmlDocument objects. 
o	public static string LoadFileContent(string fullPath)
Opens a stream on the given full file path and returns whole file's content as a string value.
o	public static string LoadFileContent(ZipArchiveEntry zipArchiveEntry)
Opens a stream on the given zip archive entry and returns whole file's content as a string value.
o	public static XmlDocument LoadXmlFileContent(ZipArchiveEntry zipArchiveEntry)
Opens a stream on the given zip archive entry and returns whole file's content as a XmlDocument object.
o	public static void SaveFileContent(string fullPath, string updatedContent)
Opens a stream on the given full file path and saves a file with a content provided in a argument.
o	public static void SaveFileContent(string fullPath, XmlDocument updatedContent)
Opens a stream on the given full file path and saves a file with a content provided in a argument
o	public static void SaveZipArchiveEntry(ZipArchiveEntry zipArchiveEntry, string updatedContent)
Opens a stream on the given zip archive entry and saves a file with a content provided in a argument.
o	public static void SaveZipArchiveEntry(ZipArchiveEntry zipArchiveEntry, XmlDocument updatedContent)
Opens a stream on the given zip archive entry and saves a file with a content provided in a argument.
•	ListFunctions is a static class containing a functions for various settheoretical operations on List<string> for example intersection (which is implemented for IEumerable objects). 
o	public static List<string> ListIntersection(List<string> stringListOne, List<string> stringListTwo)
Returns an interection of two lists of strings.
o	public static List<string> ListRelativeComplement(List<string> stringListOne, List<string> stringListTwo)
Returns a relative complement of first list argument with the other.
o	public static List<string> ListSymmetricalDifference(List<string> stringListOne, List<string> stringListTwo)
Returns a symmetrical difference of two lists of strings.
o	public static string ListJoinWithNewline(List<string> stringList)
Joins a list of strings with \n into one string.
•	MessageFunctions is a static class containing a functions for errors/error handling. One division of the functions is checks the xlz elements for the specific conditions and adds a message to the log (represented by the List<string> object) and the second division is handling the log file. 
o	public static bool IsSourceNull(string transUnitId, Source source, List<string> stringList)
Checks whether the Source object posses null XmlNode. If yes, then message is added to the validation log (list of strings).
o	public static bool IsTargetNull(string transUnitId, Target target, List<string> stringList)
Checks whether the Target object posses null XmlNode. If yes, then message is added to the validation log (list of strings).
o	public static bool IsSourceEmpty(string transUnitId, Source source, List<string> stringList)
Checks whether the Source object contains an empty XmlNode. If yes, then message is added to the validation log (list of strings).
o	public static bool IsTargetEmpty(string transUnitId, Target target, List<string> stringList)
Checks whether the Target object contains an empty XmlNode. If yes, then message is added to the validation log (list of strings).
o	public static bool IsTranslationDifferent(string transUnitId, Source source, Target target, List<string> stringList)
Checks whether the Target object's InnerText property returns a list of elements the same as of Source objects's. If yes, then message is added to the validation log (list of strings).
o	public static bool IsTaggingDifferent(string transUnitId, Source source, Target target, List<string> stringList)
Checks whether the Target object's InnerTags property returns a list of elements the same as of Source objects's. If no, then message is added to the validation log (list of strings).
o	public static void IsTranslatableTransUnitValid(TransUnit transUnit, List<string> infoList)
Checks whether the translatable TransUnit object is valid according to the xliff standards. If no, then message is added to the validation log (list of strings).
o	public static void ThrowExceptionsFromList(List<string> stringList)
Throws an execption basing on the log message list. If the list is nonempty, the message is thrown joined exception.
o	public static bool IsValid(List<string> stringList)
Checks whether the log message list is empty or not. If yes, it returns "false", otherwise, it returns "true".
•	ValidationFunctions is a static class containing a functions for xlz element’s validations. 
o	public static void ValidateTranslatableTransUnit(TransUnit transUnit, List<string> listString)
Validate non-null and translatable trans unit node.
o	public static void ValidateUntranslatableTransUnit(TransUnit transUnit, List<string> listString)
Validate non-null and untranslatable trans unit node.
o	public static void ValidateTransUnitList(List<XmlNode> transUnitList, List<string> listString)
Validate list of translatable TransUnit objects.
o	public static void ValidateXlfFile(Xlf xlfFile, List<string> listString)
Validate xliff file.
o	public static void ValidateXlzFile(Xlz xlzFile, List<string> listString)
Validate xlz file.
o	public static void ValidateXlz(string xlzFilePath, List<string> listString)
Validate an xlz file under the passed file path.
•	TextFunctions is a static class containing a functions for text processing. 
o	Fields: 
	public static Regex regexTag;
A static field which stores a regex expression that matches all the tags.
	public static Regex regexText
	A static field which stores a regex expression that matches all except tags.
o	Methods:
	public static List<string> TagList(string searchedText)
Searches through the passed string for tags - strings that matches regexTag and returns a list of strings.
	public static List<string> TextList(string searchedText)
Searches through the passed string for text (not including tags) - strings that matches regexText and returns a list of strings.
	public static List<string> ConvertMatchesToStringList(MatchCollection matchesCollection)
Converts MatchCollection object into the list of strings.
•	XmlFunctions is a static class containing a functions for xml files processing. 
o	public static XmlDocument LoadXmlDocument(string xmlContent)
Parses a string with xml content to XmlDocument with special predefined settings [Preserve Whitespace: On].
o	public static string SaveXmlDocument(XmlDocument xmlDocument)
Sames an XmlDocument object into a string with xml formatting (indent).
o	public static List<XmlNode> ConvertXmlNodeList(XmlNodeList xmlNodeList)
Converts XmlNodeList into generics List<XmlNode>.
Both scripts contains a merge of all described classes. And both of them use them. What are the differences?
