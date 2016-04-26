In this tutorial you will learn how to write an annotator using UIMA and uimaFit.

# The ReverseTokenizer

The ReverseTokenizer is a simple annotator that takes the token in a CAS, reverse them and store the text back in the CAS, in a special field of a type that we will define, namely the ReverseToken.

## Setting up the project

Open Eclipse and create a new Maven project.

Open the pom.xml file with the POM editor and add the following dependencies:

* DKPro: search for "dkpro core asl"
* uimaFit: search for "uimafit core"
* the Stanford CoreNLP annotators: search for "dkpro stanford"

## A Runner class for the tokenizer

Let's write together a Java program that runs a tokenizer on some text. We will need to:

* create a JCas with the JCasFactory and fill it with some text
* create the tokenizer analysis engine with the AnalysisEngineFactory
* run the segmenter on the text
* iterate over the tokens and print them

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

Lastly, copy the desc/Iyas/ReverseToken.xml file into the following folders:  
src/main/resources/desc/Iyas/  
src/test/resources/desc/Iyas/

### Writing the annotator

Create the ReverseTokenizer class in the qa.qcri.qf.reversetokenizer package and write this code:



	package qa.qcri.qf.reversetokenizer;
	
	import java.io.FileInputStream;
	import java.io.FileNotFoundException;
	import java.io.IOException;
	import java.io.InputStream;
	
	import opennlp.tools.tokenize.Tokenizer;
	import opennlp.tools.tokenize.TokenizerME;
	import opennlp.tools.tokenize.TokenizerModel;
	import opennlp.tools.util.Span;
	
	import org.apache.uima.analysis_engine.AnalysisEngineProcessException;
	import org.apache.uima.fit.descriptor.ConfigurationParameter;
	import org.apache.uima.fit.descriptor.TypeCapability;
	import org.apache.uima.jcas.JCas;
	
	import qa.qcri.qf.type.ReverseToken;
	
	@TypeCapability(
			outputs = {
					"qa.qcri.qf.type.ReverseToken"
			})
	public class ReverseTokenizer extends org.apache.uima.fit.component.JCasAnnotator_ImplBase {
		
		public static final String PARAM_TOKENIZER_MODEL = "tokenizerModel";
		@ConfigurationParameter(name = PARAM_TOKENIZER_MODEL)
		private String tokenizerModel;
		
		private Tokenizer tokenizer;
	
		@Override
		public void process(JCas cas) throws AnalysisEngineProcessException {
			
			// Lazy loading
			if(this.tokenizer == null) {
				init();
			}
			
			String text = cas.getDocumentText();
			
			Span tokenSpans[] = tokenizer.tokenizePos(text);
			
			for(Span span : tokenSpans) {
				String token = text.substring(span.getStart(), span.getEnd());
				String reversedToken = new StringBuilder(token).reverse().toString();
				
				ReverseToken reverseToken = new ReverseToken(cas);
				reverseToken.setReversedToken(reversedToken);
				reverseToken.setBegin(span.getStart());
				reverseToken.setEnd(span.getEnd());
				reverseToken.addToIndexes();
			}
		}
	
		private void init() {
			try {
				InputStream modelIn = new FileInputStream(this.tokenizerModel);			
				TokenizerModel model = new TokenizerModel(modelIn);		
				this.tokenizer = new TokenizerME(model);
			} catch (FileNotFoundException e) {
				e.printStackTrace();
			} catch (IOException e) {
				e.printStackTrace();
			}
		}
	
	}


### Running the annotator

Create the ReverseTokenizerRunner class in the package and write this code:



	package qa.qcri.qf.reversetokenizer;
	
	import static org.apache.uima.fit.factory.AnalysisEngineFactory.createEngineDescription;
	
	import org.apache.uima.UIMAException;
	import org.apache.uima.fit.factory.AnalysisEngineFactory;
	import org.apache.uima.fit.factory.JCasFactory;
	import org.apache.uima.jcas.JCas;
	import org.uimafit.util.JCasUtil;
	
	import qa.qcri.qf.type.ReverseToken;
	import qa.qcri.qf.pipeline.Analyzer;
	import qa.qcri.qf.pipeline.retrieval.Analyzable;
	import qa.qcri.qf.pipeline.retrieval.SimpleContent;
	import qa.qcri.qf.pipeline.serialization.UIMANoPersistence;
	
	public class ReverseTokenizerRunner {
		
		public static void main(String[] args) {
	
			Analyzable test = new SimpleContent("test", "This is an example.");
			
			try {
				Analyzer analyzer = new Analyzer(new UIMANoPersistence());
				
				analyzer.addAE(AnalysisEngineFactory
						.createEngine(createEngineDescription(ReverseTokenizer.class,
								ReverseTokenizer.PARAM_TOKENIZER_MODEL,
								"src/test/resources/opennlp-tokenizer/en-token.bin")));
				
				JCas cas = JCasFactory.createJCas();
				
				analyzer.analyze(cas, test);
				
				for(ReverseToken token : JCasUtil.select(cas, ReverseToken.class)) {
					System.out.println(token.getCoveredText() + " " + token.getReversedToken());
				}
				
			} catch (UIMAException e) {
				e.printStackTrace();
			}
		}
	}


Now run this class and look at the output.

### Possible errors

* **the** `ReverseToken` **type is undefined**. For some unknown reason, the ReverseToken.xml files that you have copied in `src/main/resources/desc/Iyas/` and `src/test/resources/desc/Iyas/` may contain only the class definition. If this happens, you should check the `desc/Iyas/ReverseToken.xml` file content which should be the same as following:
    
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <typeSystemDescription xmlns="http://uima.apache.org/resourceSpecifier">
        <name>ReverseToken</name>
        <description/>
        <version>1.0</version>
        <vendor/>
      <types>
        <typeDescription>
          <name>qa.qcri.qf.type.ReverseToken</name>
          <description/>
          <supertypeName>uima.tcas.Annotation</supertypeName>
          <features>
            <featureDescription>
              <name>ReversedToken</name>
              <description/>
              <rangeTypeName>uima.cas.String</rangeTypeName>
            </featureDescription>
          </features>
        </typeDescription>
      </types>
    </typeSystemDescription>
```

If any of the files is different, you may need to rebuild the `ReverseToken.xml` file as explained [before](https://github.com/mnicosia/minimalpipeline/wiki/How-to-write-an-annotator#creating-the-reversetoken-type).