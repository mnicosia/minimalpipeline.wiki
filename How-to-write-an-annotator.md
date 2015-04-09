In this tutorial you will learn how to write an annotator using UIMA and uimaFit.

# The ReverseTokenizer

The ReverseTokenizer is a simple annotator that performs text tokenization and in addition memorizes the reversed text of a token in a special field of a type that we will define, namely the ReverseToken.

## Wrapping the OpenNLP tokenizer into an annotator

Most of the time, you will develop a processor with a well defined API and you will want to build an annotator out of it.

We will use the OpenNLP tokenizer as our reference processor.

Download the OpenNLP distribution:
http://apache.fastbull.org//opennlp/opennlp-1.5.3/apache-opennlp-1.5.3-bin.tar.gz

And the tokenizer model:
http://opennlp.sourceforge.net/models-1.5/en-token.bin

Here you will find some documentation about using the Java API of the OpenNLP Tokenizer:
http://opennlp.apache.org/documentation/manual/opennlp.html#tools.tokenizer

### Running the tokenizer

Deflate the OpenNLP distribution archive.

Create a new "opennlp-tokenizer/" directory in the pipeline main folder.

Copy the JARs under lib/ in the OpenNLP distribution folder to this new directory.

Copy also the en-token.bin model in that directory.

We will write our code in the src/test/ directory of the minimalpipeline project. Thus, copy the opennlp-tokenizer/ folder into src/test/resources

Add to the build path the JARs in he src/test/opennlp-tokenizer/ folder. Add only the maxent and tools JARs. Actually, the OpenNLP dependencies are already handled by Maven in our project. Thus the OpenNLP classes were available. But this is the correct procedure for adding a new tool in a pipeline, whenever the correspondent Maven package is not available.

Create a new test package in src/test/. Name it qa.qcri.qf.reversetoknizer.

Create the OpenNLPTokenizerRunner class in this package.


	package qa.qcri.qf.reversetokenizer;
	
	import java.io.FileInputStream;
	import java.io.FileNotFoundException;
	import java.io.IOException;
	import java.io.InputStream;
	
	import opennlp.tools.tokenize.Tokenizer;
	import opennlp.tools.tokenize.TokenizerME;
	import opennlp.tools.tokenize.TokenizerModel;
	import opennlp.tools.util.Span;
	
	public class OpenNLPTokenizerRunner {
	
		public static void main(String[] args) {
	
			InputStream modelIn = null;
			try {
				modelIn = new FileInputStream("src/test/resources/opennlp-tokenizer/en-token.bin");
				
				TokenizerModel model = new TokenizerModel(modelIn);
				
				Tokenizer tokenizer = new TokenizerME(model);
				
				String tokens[] = tokenizer.tokenize("An input sample sentence.");
				
				Span tokenSpans[] = tokenizer.tokenizePos("An input sample sentence.");
				
				for(String token : tokens) {
					System.out.println(token);
				}
				
				for(Span span : tokenSpans) {
					System.out.println(span.getStart() + " " + span.getEnd());
				}
	
			} catch (FileNotFoundException e) {
				e.printStackTrace();
			} catch (IOException e) {
				e.printStackTrace();
			} finally {
				if (modelIn != null) {
					try {
						modelIn.close();
					} catch (IOException e) {
					}
				}
			}
		}
	}

### Creating the ReverseToken type

Let's create the ReverseToken type using the UIMA tools in Eclipse.

Right click on the project name and click New > Other > UIMA > Typesystem...

Use desc/Iyas as parent folder and ReverseToken.xml as type name.

The TypeSystem editor will pop up. Click on Add Type and use qa.qcri.qf.type.ReverseToken as the type name.

Click on the new type and on the add button. Create a ReversedToken feature and set String as its range.

Now click on the JCasGen button.

Now add the following line:
classpath*:desc/Iyas/ReverseToken.xml

to these files:
src/main/resources/META-INF/org.apache.uima.fit/types.txt
src/test/resources/META-INF/org.apache.uima.fit/types.txt

This is essential for the automatic detection of types of uimaFit.


