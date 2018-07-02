Tokens can be inserted into a format field in the options page as `$TokenName$`.

# Global tokens
Global tokens are valid in all templates, including test file name and all content templates.

| Token | Description | Example |
| --- | --- | --- |
| Namespace | The namespace for the test class. Generated automatically from the default namespace for the test project, plus the subdirectory the test is generated under. | MyTests.Services |
| ClassName | The name of the class being tested. | LoggerService |
| ClassNameShort | An abbreviated version of the class name, used as a shorthand reference to the class. This is in PascalCase. | _For a tested class LoggerService ->_<br/>Service |

# Main content tokens
Main content tokens are valid for the main template in the "Test File Contents" section.

| Token | Description | Example |
| --- | --- | --- |
| UsingStatements | All the using statements required for the file. Will include the test framework, mock framework and all referenced types from the tested class dependencies and the tested class itself. | using NSubstitute;<br/>using MyLibrary.Services;<br/>using System.Collections.Generic;<br/>using Xunit; |
| MockFieldDeclarations | Declarations for the mock object fields. | private IStorage&lt;string&gt; subStorageString;<br/>private ISomeInterface subSomeInterface; |
| MockFieldInitializations | Initializations for the mock object fields. | this.subStorageString = Substitute.For&lt;IStorage&lt;string&gt;&gt;();<br/>this.subSomeInterface = Substitute.For&lt;ISomeInterface&gt;(); |
| ExplicitConstructor | The constructor for the tested class, with all dependencies from mock fields passed in. | return new LoggerService(<br/>&nbsp;&nbsp;&nbsp;&nbsp;this.subSomeInterface,<br/>&nbsp;&nbsp;&nbsp;&nbsp;this.subSomeOtherInterface); |
| TestMethods| The test methods generated for each public method of the tested class | [TestMethod]<br/>public void AddNumbers_StateUnderTest_ExpectedBehavior()<br/>{<br/>&nbsp;&nbsp;&nbsp;&nbsp;// Arrange<br/>&nbsp;&nbsp;&nbsp;&nbsp;var unitUnderTest = CreateService();<br/>&nbsp;&nbsp;&nbsp;&nbsp;int a = TODO;<br/>&nbsp;&nbsp;&nbsp;&nbsp;int b = TODO;<br/><br/>&nbsp;&nbsp;&nbsp;&nbsp;// Act<br/>&nbsp;&nbsp;&nbsp;&nbsp;var result = unitUnderTest.AddNumbers(<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a,<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;b);<br/><br/>&nbsp;&nbsp;&nbsp;&nbsp;// Assert<br/>&nbsp;&nbsp;&nbsp;&nbsp;Assert.Fail();<br/>}|

# Interface content tokens

Interface tokens are valid for the mock field declaration format, mock field initialization format and mock object reference format. They refer to a mocked dependency that's being passed in to the tested class. For each example in the following table, assume the type is `IStorage<string>`.

| Token | Description | Example |
| --- | --- | --- |
| InterfaceName | The root interface name, minus generics | IStorage |
| InterfaceNameBase | The root interface name, minus generics, with the initial "I" removed | Storage |
| InterfaceType | The type of the interface, including generics. Is not fully qualified as the appropriate using statements should be added automatically. | IStorage&lt;string&gt; |
| InterfaceMockName | A unique name for the mock object (Pascal case) | StorageString |

# Test method tokens
Test method tokens are valid within the scope of a test method. They refer to the public method being tested (for example declared as "public int AddNumbers(int a, int b)").

| Token | Description | Example |
| --- | --- | --- |
| TestedMethodName| The name of the tested method. Only valid within the "Test method name format" section | AddNumbers |

# Token modifiers
To use a token modifier, add a period '.' and the token modifier at the end of a token name. For instance `$ClassName.CamelCase$`

| Name | Description | Example |
| --- | --- | --- |
| CamelCase | Gives a camelCased version of the value. | _LoggerService_ -><br/>loggerService |