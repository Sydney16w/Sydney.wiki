Welcome to the Sydney wiki!
var Sydney;
var SEBASTION;
var Searchbutton;
var clicked;
var Compute;
var TexttoSpeech;
var Talking;
var myFunction;

//SEBATION will read intro about himself and explain what he can do. 
onEvent("button1", "click", function( ) {
  setScreen("Infoscreen");
  playSpeech("Hello, I am Sebastion. I have been programed to answer question based on software, E-commerence, Building, Arithmetics,Security,Technonolgy, Intentional  Observation,  and Navigation systems.   I believe you can compare me to the vast system of networks. Thanks to Sydney, I am pleased to be of service and hope to evolve in later years to come.  ", "male", "English");
});


//Record your voice so SEBASTION can understand who is in charge 
onEvent("image1", "Double click", function(Recording ) {
 playSpeech("Listing Mrs. Washington", "male", "English");
 TexttoSpeech();
 getUserId()(Sydney);
 if (Sydney) {
   Talking();
 } else if (SEBASTION) {
   Recording();
 } else if (SEBASTION) {
   Recording();
 }
});





//Program SEBATION to answer question quickly and effectivly


onEvent("Searchbutton", "click", function( ) {
  setScreen("ResultsScreen");
  playSpeech("searching", "male", "English");
});


onEvent("Searchbutton", "click", function( ) {
  setScreen("ResultsScreen");
});

// Predidict what might be searched
onEvent("text_input1", "click", function( ) {
  write("Ask me a question");
});

// Websearch function
index.html


onEvent("Searchbutton", "click", function() {
  //Search for answers in the WebRequest 
  if (text_input1) {
    var text_input1;
    textInput("text_input1", "text");
  } else  {
    startWebRequest("https://www.google.com/", function(Search,status, type, content) {
      setScreen("ResultsScreen");
      Searchwrapper(status, type, content);
    });
  }
});
onEvent("searchbutton2", "click", function( ) {
  if (text_input2) {
    textInput("text_input2", "text");
    var text_input2;
  } else {
    startWebRequest("https://www.google.com/", function(status, type, content) {
      setScreen("ResultsScreen");
      var Search;
      Search(status, type, content);
    });
  }
});
onEvent("searchbutton3", "click", function(status, type, content) {
  if (__) {
    textInput("id", "text");
  } else {
    startWebRequest("https://www.google.com/", function() {
      setScreen("ResultsScreen");
      var Search;
      Search(status, type, content);
    });
  }
});
onEvent("searchbutton4", "click", function( ) {
  if (__) {
    textInput("id", "text");
  } else {
    startWebRequest("https://www.google.com/", function(status, type, content) {
      setScreen("ResultsScreen");
      var Search;
      Search(status, type, content);
    });
  }
});

//Images searched

onEvent("imageicon1", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/imghp?hl=EN", function(status, type, content, images) {
      var Search;
      Search(status, type, content, images);
      setScreen("Imagespage");
    });
  }
});
onEvent("imageicon2", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/imghp?hl=EN", function(status, type, content, images) {
      var Search;
      Search(status, type, content, images);
      setScreen("Imagespage");
    });
  }
});
onEvent("imageicon3", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/imghp?hl=EN", function(status, type, content, images) {
      var Search;
      Search(status, type, content, images);
      setScreen("Imagespage");
    });
  }
});
onEvent("imageicon4", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/imghp?hl=EN", function(status, type, content, images) {
      var Search;
      Search(status, type, content, images);
      setScreen("Imagespage");
    });
  }
});

// Map search function
onEvent("mapicon1", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/maps", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("mapicon2", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/maps", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("mapsicon3", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/maps", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("mapsicon4", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://www.google.com/maps", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});

// search for recent news function
onEvent("newsicon1", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://news.google.com/home?hl=en-US&gl=US&ceid=US:en", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("newsicon2", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://news.google.com/home?hl=en-US&gl=US&ceid=US:en", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("newsicon3", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://news.google.com/home?hl=en-US&gl=US&ceid=US:en", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});
onEvent("newsicon4", "click", function( ) {
  if (__) {
    
  } else {
    startWebRequest("https://news.google.com/home?hl=en-US&gl=US&ceid=US:en", function(status, type, content, maps) {
      var Search;
      Search(status, type, content, maps);
    });
  }
});


//data functions and control list 

var CryptocurrencyHistoricalPrices;
var Listofquestionspeopleaskontheonline;
var Navigationoftheworld;
var Words;
var CollegeMajorsIncomes;
var USGasPrices;
var CountriesandTerritories;
var InternetUsageandAccessWorldwide;
var MajorUSAirlines;
var List1;
var List2;
var List3;
var List4;
var List5;
var List6;
var List7;
var List8;
var List9;


CryptocurrencyHistoricalPrices = List1;
Listofquestionspeopleaskontheonline = List2;
Navigationoftheworld = List3;
Words = List4;
CollegeMajorsIncomes = List5;
USGasPrices = List6;
CountriesandTerritories = List7;
InternetUsageandAccessWorldwide = List8;
MajorUSAirlines = List9;


var List1 = randomNumber(1, 500);
var List2 = randomNumber(1, 500);
var List3 = randomNumber(1, 500);
var List4 = randomNumber(1, 500);
var List5 = randomNumber(1, 500);
var List6 = randomNumber(1, 500);
var List7 = randomNumber(1, 500);
var List8 = randomNumber(1, 500);
var List9 = randomNumber(1, 500);


onEvent("button1", "click", function( ) {
  
});
