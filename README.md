# portfolio-template
A basic html/css template for web concentration portfolio 1 students

Download this template and use it to build a simple portfolio website. There are lots of comments in the code to explain what is doing what, plus I have made a google presentation that will walk you through some of the things you need to do. Those slides can be found here:

https://docs.google.com/presentation/d/1ybdws_K_1xUW_wzs9dlSobAagYgSCbpZaJKJ1cLyp6k/edit?usp=sharing

Using this template requires a basic understanding of HTML and CSS

flowchart TD

    U[User Input\n(Speech / Text)]
    STT[Speech-to-Text Module]
    NLP[Parser & NLP Processing\n(Tokenization, POS, Lemmatization)]
    GRAM[ISL Grammar Engine\n(SVO → SOV Reordering)]
    HAM[HamNoSys Encoder\n(Sign Notation Mapping)]
    SIG[SiGML Generator\n(XML Sign Files)]
    AV[Avatar Animation Server\n(3D Rendering)]
    OUT[ISL Output\n(3D Sign Animation)]

    U --> STT
    STT --> NLP
    NLP --> GRAM
    GRAM --> HAM
    HAM --> SIG
    SIG --> AV
    AV --> OUT
