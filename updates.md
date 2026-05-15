## Last Update

### ShakeCpeare

A couple of days ago I was wandering around in my old projects and stumbled
upon [SlimScript](https://github.com/ysufender/SlimScript), which I use
to automate this mini devlog using the [update.sscript](../update.sscript)
script.

Anyway, I took a quick look at the update script I use, which I wrote a long
time ago and forgot how it works. A couple lines caught my attention, such as:

```
set cmd to index 0 of os.args
```

and

```
foreach line in updateContents begin
    append line to newMainContent
end
```

I like the way how it is just plain spoken language, it makes it feel like...
a script.

After that I remembered that I added 1-to-1 token macros in the form of
`@macro <token_to_replace> <token_to_place>`. For some reason I didn't
add it to the documentation but whatever. The thing is, it is possible to
change the whole look of the language using said macros, for example:

```
where damaged one be
there's vigor that's the health of one
now the health of one is less vigor sadly
poor one
here

where South be place that looks heavenly also beautiful here
there's player that's from South
announce the name of player
now player is truly damaged player
```

I used a macro set that would turn this seemingly prose text into
a valid SlimScript script. It prints Jack by the way.

But since SlimScript is insanely slow, and the macro system is limited, I thought
maybe it is possible to do such thing in another language. Then I decided to turn
C into a full spoken language programming language.

And then, [ShakeCpeare](https://github.com/ysufender/ShakeCpeare) was born.

You can do fun things like:

```
the status main function is an action
with the body that is this program
there is this individual that is a man
known as Jack by some
print that man line at once
the program should end now
```

And it is a completely valid C program. How cool is that?

## History

- [ShakeCpeare](https://codeberg.org/ysufender/.profile/src/branch/master/updates/ShakeCpeare.md) - [19/01/2026]
- [Working On A Compiler](https://codeberg.org/ysufender/.profile/src/branch/master/updates/Working_On_A_Compiler.md) - [15/11/2025]
- [CSR and stdlib are out](https://codeberg.org/ysufender/.profile/src/branch/master/updates/CSR_and_stdlib_are_out.md) - [22/07/2025]
- [JASM 0.1.0 Is Out](https://codeberg.org/ysufender/.profile/src/branch/master/updates/JASM_0_1_0_Is_Out.md) - [16/07/2025]
- [CSR Update](https://codeberg.org/ysufender/.profile/src/branch/master/updates/CSR_Update.md) - [25/05/2025]
- [CSR Communication Between Processes](https://codeberg.org/ysufender/.profile/src/branch/master/updates/CSR_Communication_Between_Processes.md) - [25/01/2025]
- [JASM Fixes and CSR](https://codeberg.org/ysufender/.profile/src/branch/master/updates/JASM_Fixes_and_CSR.md) - [23/01/2025]
- [Current State of CSR](https://codeberg.org/ysufender/.profile/src/branch/master/updates/Current_State_of_CSR.md) - [04.01.2025]
- [About JASM and CSR](https://codeberg.org/ysufender/.profile/src/branch/master/updates/About_JASM_and_CSR.md) - [10.12.2024]
- [Most Recent Update Is Now Shown On README](https://codeberg.org/ysufender/.profile/src/branch/master/updates/Most_Recent_Update_Is_Now_Shown_On_README.md) - [28.08.2024]
- [About CSLB](https://codeberg.org/ysufender/.profile/src/branch/master/updates/About_CSLB.md) - [28.08.2024]
- [Now With the Dates](https://codeberg.org/ysufender/.profile/src/branch/master/updates/Now_With_the_Dates.md) - [28.08.2024]
- [Initial Update and Updates Page](https://codeberg.org/ysufender/.profile/src/branch/master/updates/Initial_Update_and_Updates_Page.md)
