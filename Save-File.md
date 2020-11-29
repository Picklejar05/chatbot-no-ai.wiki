This programe uses a JSON format save file, `responses.json`. When you say something to the program, it will find the most similar key (using Jaccard similarity) and return its value. An example save created from my initial test with the program would be:

    {"What version is this?": "idk, version numbers are confusing.", "How dumb are you?": "very.", "Hi!": "Hello!", "": "Hi", "hmm. Hi": "hello", "hmm. hello": "hi", "hello": ":)", "hmm. :)": ":)", ":)": "cool, you're learning!", "hmm. cool, you're learning!": "thanks..?", "hmm. thanks..?": "sorry", "hmm. sorry": "np", "hmm. np": "judgemental much?", "hmm. judgemental much?": "sorry"}

this is a bit of a mess, so I'll pretty it up for you:

    {
        "What version is this?": "idk, version numbers are confusing.",
        "How dumb are you?": "very.",
        "Hi!": "Hello!",
        "": "Hi",
        "hmm. Hi": "hello",
        "hmm. hello": "hi",
        "hello": ":)",
        "hmm. :)": ":)",
        ":)": "cool, you're learning!",
        "hmm. cool, you're learning!": "thanks..?",
        "hmm. thanks..?": "sorry",
        "hmm. sorry": "np",
        "hmm. np": "judgemental much?",
        "hmm. judgemental much?": "sorry"
    }

You'll probably notice that a lot of the keys start with `hmm. `. This is because, as a failsafe, it will return what you said preceded by `hmm. ` whenever all of the saved keys have a similarity score of `0.0`. It will learn new responses by seing how you respond to what it says, and it considers what you said as a "reasonable response" to what it said, and remembers. This is probably why more advanced and popular chatbots (such as cleverbot) will often say that they are humans, everyone they know are humans.