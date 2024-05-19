Welcome to the practice_repository wiki!
Learning the Markdown Syntax <br>
Words

## Table of Contents
1. [Multiplication Table-ish](#Multiplication-Table-ish)
2. [Table About Domestic Pets](#Table-About-Domestic-Pets)
3. [Table About Domestic Pets](#table-about-domestic-pets-1)
    - 3.1 [Random Subheading](#random-subheading)
        - 3.1.1 [Subheading to a Subheading](#Subheading-to-a-Subheading)
4. [Pictures of Cute Pets](#pictures-of-cute-pets)

## Multiplication Table-ish
1x1 | 2x2 | 3x3
--- | --- | ---
Answer: 1 | Answer: 4 | Answer: 9

## Table About Domestic Pets
Pet | Description
--- | ---
Dog | Silly goofs that bork
Cat | Schemey things that mow
Bord | Flying things that sqwuak and peck

## Table About Domestic Pets
I wrote this header to play around with duplicate headers to see the URL differences

### Random Subheading
Trying to add a subheading to the TOC

#### Subheading to a Subheading
Adding a subheading to a subheading

## Pictures of Cute Pets
![chow chow](https://github.com/jansencir/practice_repository/blob/main/chow_chow.jpeg)
![tuxedo car](https://github.com/jansencir/practice_repository/blob/main/tuxedo_cat.jpeg)
![bord](https://github.com/jansencir/practice_repository/blob/main/cockatiel.jpeg)

## HTML Style Pictures of Cute Pets
Goal was to resize items because I couldn't do it with the Markdown style

<img src="https://raw.githubusercontent.com/jansencir/practice_repository/main/chow_chow.jpeg" width="500"> <br>
<img src="https://raw.githubusercontent.com/jansencir/practice_repository/main/tuxedo_cat.jpeg" width="500"> <br>
<img src="https://raw.githubusercontent.com/jansencir/practice_repository/main/cockatiel.jpeg" width="500">


[click here to look at cute pets](https://www.google.com/search?sca_esv=94fa641d5e31d942&sca_upv=1&sxsrf=ADLYWIKy2CppucCsva_GWB3h_9rWyw6MmQ:1715846876971&q=cute+pet+pictures&tbm=isch&source=lnms&prmd=isvnbtz&sa=X&sqi=2&ved=2ahUKEwig0Nzc25GGAxXQj-4BHRttA4IQ0pQJegQIERAB)

### HTML Style of Adding a Video of Pets

<div align="left"> 
	<a href=”https://www.youtube.com/watch?v=Mx_7uZhKL84”> 
		<img src="https://img.youtube.com/vi/Mx_7uZhKL84/0.jpg" style="width:100%;"> 
	</a> 
</div>

<div align="left"> 
	<a href="https://www.youtube.com/watch?v=Z-vZuBX0Cmk"> 
		<img src="https://img.youtube.com/vi/Z-vZuBX0Cmk/0.jpg" style="width:100%;"> 
	</a> 
</div>


If a video does not shows up above this text it did not work. <br>
Will try to make it work again... but not now, I've been stuck on it since last night.

Figured out why the HTML Version wasn't working for my video:
- I typed the initial HTML Code in Google Docs and it was using these quotes > ”
- GitHub Wiki Markdown uses this > "
- Google Docs has a curve to it ( ” ), GitHub Wiki Markdown is just straight ( " )

### Markdown Style of Adding a Video of Pets
[![Dog with Mini Cars](https://i.ytimg.com/vi/Mx_7uZhKL84/hqdefault.jpg?sqp=-oaymwEcCNACELwBSFXyq4qpAw4IARUAAIhCGAFwAcABBg==&rs=AOn4CLCpCgsEqNsHJkzpWhyvr8g3P75wTg)](https://www.youtube.com/watch?v=Mx_7uZhKL84 "German Shepherd Puppy Meets Mom Cat with Newborn Kittens for the First Time")
 

