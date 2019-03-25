In der Dokumentation dieser Projektarbeit wurde in der [Einarbeitung](Dokumentation/Einarbeitung) zunächst ein grundlegendes Verständnis für die Funktionsweise von 3D GANs geschaffen.

Anschließend wurde der Verlauf des Projekts und der Entwicklung dokumentiert. Dieser lässt sich in die fünf Schritte [Auswahl](Dokumentation/Entwicklungsverlauf#1-auswahl-der-entwicklungsumgebung) und [Einrichtung](Dokumentation/Entwicklungsverlauf#2-einrichtung-der-entwicklungsumgebung) der Entwicklungsumgebung sowie [Generierung](Dokumentation/Entwicklungsverlauf#3-generierung-von-3d-modellen), [Interpolation](Dokumentation/Entwicklungsverlauf#4-interpolation) und [Visualisierung](Dokumentation/Entwicklungsverlauf#5-visualisierung) von 3D-Modellen unterteilen. 

Darüber hinaus lassen sich in den einzelnen Schritten die drei verschiedenen Ansätze erkennen, die im Rahmen der Projektarbeit verfolgt wurden: _3dgan-release_ [[WU16]](Dokumentation/Quellenangaben), _3D-IWGAN_ [[SM17]](Dokumentation/Quellenangaben) und das _coms-project_ [[RP17]](Dokumentation/Quellenangaben).

Insbesondere wurde für jeden Ansatz geprüft, ob sich dieser zur Interpolation zwischen zwei 3D-Objekten einer Klasse eignet. Im Rahmen dieser Projektarbeit konnte ausschließlich der Quellcode des _coms-project_ [[RP17]](Dokumentation/Quellenangaben) für eine korrekte Interpolation genutzt werden. Hierbei ist aufgefallen, dass sich nicht jedes Zufallsvektor-Paar für eine Interpolation eignet. Bei einzelnen Versuchen kam es zu einer Voxel-Artefakt-Bildung am Rand der 3D-Szene.

Eine Generierung von 3D-Modellen konnte mit jedem der Ansätze erreicht werden.

Um die Ergebnisse zu überprüfen, wurden zwei Visualisierungsskripte geschrieben. Eines öffnet das 3D-Programm MeshLab für jedes Objekt und erstellt automatisiert Screenshots, das zweite erstellt ein Video der Interpolation mithilfe des 3D-Programms Blender.

Die ersten Wochen dieser Projektarbeit wurden zur Schaffung einer Grundlage zur Verwendung von Docker-Containern auf Hochschul-Rechnern genutzt. Dies war aufgrund der fehlenden Adminrechte und den Hochschul-Proxy keine triviale Aufgabe. Die hierfür notwendigen Befehle sind in den Dockerfiles dokumentiert.

Als nächste Schritte sehen wir eine Weiterentwicklung der Interpolation, um ein Morphing zwischen 3D-Objekten verschiedener Klassen zu ermöglichen. Auch eine tiefere Einarbeitung in den Interpolationscode wäre sinnvoll, um beispielsweise zu verstehen, warum sich bei einzelnen Kombinationen Artefakte bilden, und wie diese umgangen oder im Voraus detektiert werden können. Wohl möglich kann man durch anpassen der Gewichte der Lernfortschritte und anderen Parametern auch bessere Ergebnisse erzielen.

Abschließend lässt sich sagen, dass eine Interpolation zwischen 3D-Objekten mithilfe von GANs möglich ist, die bestehenden Quelltexte aber nur in seltenen Fällen 1:1 in der eigenen Entwicklungsumgebung funktionieren. Mit dieser Arbeit wurde ein Dockerfile (*lfm_coms*) entwickelt, das einen plattformübergreifenden Interpolations-Test mit wenigen Befehlen ermöglicht. 