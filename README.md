% Compile with: pdflatex resume.tex (run TWICE) -- or use Overleaf.
% Put your photo as "photo.jpg" in the same folder.
\documentclass[10pt,a4paper]{article}
\usepackage[margin=0pt]{geometry}
\usepackage[T1]{fontenc}
\usepackage[scaled=0.95]{helvet}
\renewcommand{\familydefault}{\sfdefault}
\usepackage{xcolor}
\usepackage{tikz}
\usepackage{graphicx}
\usepackage{enumitem}
\usepackage{fontawesome5}
\usepackage{microtype}
\usepackage{ragged2e}
\usepackage[hidelinks]{hyperref}
\usetikzlibrary{calc}

\definecolor{navy}{HTML}{323B4C}
\definecolor{sidebar}{HTML}{E6E6E6}
\definecolor{textgrey}{HTML}{3A3A3A}
\color{textgrey}
\pagestyle{empty}
\setlength{\parindent}{0pt}
\setlist[itemize]{leftmargin=12pt,itemsep=1pt,topsep=1pt,parsep=0pt}

% ---------- helpers ----------
\newcommand{\sideheading}[1]{%
  \vspace{12pt}
  {\color{navy}\bfseries\large\textls[150]{\MakeUppercase{#1}}}\\[-3pt]
  {\color{navy}\rule{\linewidth}{0.8pt}}\\[4pt]}

\newcommand{\mainheading}[2]{%
  \vspace{9pt}
  \noindent\hspace{-26pt}\tikz[baseline=-0.6ex]\node[circle,fill=navy,text=white,inner sep=4.5pt]{\small #2};%
  \hspace{8pt}{\color{navy}\bfseries\large\textls[150]{\MakeUppercase{#1}}}\\[-2pt]
  {\color{navy}\rule{\linewidth}{0.8pt}}\\[3pt]}

% title, right-aligned text, subtitle, bullets
\newcommand{\job}[4]{%
  \vspace{4pt}\noindent
  {\bfseries #1}\hfill #2\\
  #3\\[1pt]
  #4}

% project entry: title, tools, bullets
\newcommand{\pjob}[3]{%
  \vspace{4pt}\noindent
  {\bfseries #1}\hfill #2\\[1pt]
  #3}

\newcommand{\contactline}[2]{{\color{navy}#1}\hspace{8pt}{\small #2}\\[6pt]}

\begin{document}

% ---------- background shapes ----------
\begin{tikzpicture}[remember picture,overlay]
  \fill[sidebar] (current page.north west) ++(0,-4.5) rectangle ($(current page.south west)+(6.2,0)$);
  \fill[navy] (current page.north west) rectangle ($(current page.north east)+(0,-4.5)$);
  \node[anchor=west,text=white,font=\fontsize{28}{30}\selectfont\bfseries] at ($(current page.north west)+(7.7,-1.7)$) {MINTOPRABHU J};
  \node[anchor=west,text=white,font=\large] at ($(current page.north west)+(7.7,-2.8)$) {B.TECH ECE STUDENT | SEEKING INTERNSHIP};

  % photo (circle)
  \IfFileExists{photo.jpg}{%
    \begin{scope}
      \clip ($(current page.north west)+(3.3,-3.3)$) circle (2.2);
      \node at ($(current page.north west)+(3.3,-3.3)$) [yshift=-1.0cm] {\includegraphics[width=5.2cm]{photo.jpg}};
    \end{scope}}{}
  \draw[white,line width=3pt] ($(current page.north west)+(3.3,-3.3)$) circle (2.2);
  % timeline line
  \draw[navy,line width=0.8pt] ($(current page.north west)+(6.9,-5.9)$) -- ($(current page.south west)+(6.9,1.0)$);
\end{tikzpicture}

% ---------- left column ----------
\hspace*{0.7cm}%
\begin{minipage}[t]{5.4cm}
  \vspace*{5.4cm}
  \sideheading{Contact}
  \contactline{\faPhone*}{+91 8754552445}
  \contactline{\faEnvelope}{\href{mailto:mintoprabhu.j@gmail.com}{mintoprabhu.j@gmail.com}}
  \contactline{\faLinkedin}{\href{https://www.linkedin.com/in/mintoprabhu-j}{\footnotesize\mbox{linkedin.com/in/mintoprabhu-j}}}
  \contactline{\faGithub}{\href{https://github.com/jmintoprabhu-crypto/MINTOPRABHU-J}{\footnotesize\mbox{github.com/jmintoprabhu-crypto}}}

  \sideheading{Skills}
  \small
  {\bfseries Programming}\\ C, C++, Python\\[4pt]
  {\bfseries Hardware \& Embedded}\\ ESP32, Arduino, Sensor Integration, Relay Interfacing, Hardware Testing\\[4pt]
  {\bfseries Engineering Tools}\\ ANSYS HFSS, MATLAB, Microsoft Excel\\[4pt]
  {\bfseries Domains}\\ RF \& Microwave, Antenna Design, Embedded Systems, IoT

  \sideheading{Certifications}
  \footnotesize
  \begin{itemize}[leftmargin=10pt,itemsep=2pt,topsep=0pt]
    \item Python for Data Science, AI \& Development
    \item Computer Vision App with Azure Cognitive Services
    \item Project Management Foundations: Communication
    \item Troubleshooting of Electronic Circuits through Computer-Aided Tools
    \item Digital Design with Verilog -- NPTEL
    \item Programming for Data Analytics -- L\&T EduTech
  \end{itemize}
\end{minipage}%
\hspace{1.3cm}%
% ---------- right column ----------
\begin{minipage}[t]{11.5cm}
  \vspace*{5.1cm}
  \small
  \mainheading{Profile}{\faUser}
  \justifying
  Third-year Electronics and Communication Engineering student with practical experience in RF and
  microwave research, antenna design, embedded hardware development and IoT-based systems.
  Experienced in ESP32 prototyping, sensor integration, hardware testing and antenna simulation using
  ANSYS HFSS. Seeking an internship in Electronics, Embedded Systems or RF \& Microwave Engineering.

  \mainheading{Education}{\faGraduationCap}
  \noindent{\bfseries B.Tech -- Electronics and Communication Engineering}\hfill Jul 2024 -- May 2028\\
  CHRIST (Deemed to be University), Bengaluru $|$ {\bfseries CGPA:} 7.13 / 10.0\\[4pt]
  \noindent{\bfseries State Board, St. Mary's Matric Hr.Sec. School, Mettur Dam}\hfill 2022 -- 2024\\
  Class XII: 67.83\% $|$ Class X: 69.6\%

  \mainheading{Internship}{\faBriefcase}
  \job{Research Intern -- RF \& Microwave Research Lab}{May 2026}{CHRIST (Deemed to be University), Bengaluru}{%
    \begin{itemize}
      \item Contributed to research on an AMC-integrated antenna for 6G applications.
      \item Designed a wheel antenna operating at 7.2 GHz using ANSYS HFSS.
      \item Participated in antenna modelling and simulation; contributed to research paper preparation (conference submission pending).
    \end{itemize}}

  \mainheading{Projects}{\faLaptopCode}
  \pjob{AMC-Integrated Antenna Design for 6G}{ANSYS HFSS}{%
    \begin{itemize}
      \item Team project on an AMC-integrated antenna; designed a 7.2 GHz wheel antenna and took part in modelling and simulation.
    \end{itemize}}
  \pjob{Real-Time Sign Language to Speech}{ESP32, Sensors}{%
    \begin{itemize}
      \item Hardware development and testing of a wearable translator using flex sensors and MPU6050 for gesture detection.
      \item Built the mobile app for Bluetooth communication and output; helped develop the prototype and demo it to faculty.
    \end{itemize}}
  \pjob{Smart Classroom Automation System}{ESP32, Relays, Sensors}{%
    \begin{itemize}
      \item Built a prototype for automated classroom lighting and fan control, and worked on mobile app integration.
    \end{itemize}}

  \mainheading{Activities}{\faUsers}
  \noindent{\bfseries IEEE Student Branch Member, CHRIST}\hfill Jan 2025 -- Dec 2025\\
  Took part in IEEE technical events, workshops and seminars.\\[3pt]
  \noindent{\bfseries IEEE Robotics \& Automation Hackathon (24 hrs)}\\
  Independently developed the hardware and mechanical aspects of a terrain-adaptive robot.
\end{minipage}

\end{document}gn, Embedded Systems, and Electronics Engineering</i></p>
