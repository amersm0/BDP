#Sabri Amer DOB jan 11
from mrjob.job import MRJob
import re
from spellchecker import SpellChecker

WORD_RE = re.compile(r"[\w']+")

dictionary = SpellChecker(language='en')

class MRWordFreqCount(MRJob):

    def mapper(self, _, line):
        for word in WORD_RE.findall(line):
            if word not in dictionary:
                yield word.lower(), 1

    def combiner(self, word, counts):
        yield word, sum(counts)

    def reducer(self, word, counts):
        yield word, sum(counts)


if __name__ == '__main__':
    MRWordFreqCount.run()

"""
"'til"  1
"0"     1
"abbott"        1
"albus" 2
"algie" 3
"anne"  1
"baron'll"      1
"blackpool"     1
"blaise"        1
"brocklehurst"  1
"bulstrode"     1
"crabbe"        1
"draconis"      1
"dudley"        2
"dumbledore"    9
"dumbledore's"  2
"dursleys"      1
"eclairs"       1
"enid"  1
"finnigan"      2
"firsties"      1
"fletchley"     1
"fred"  1
"gayle" 1
"gryffindor"    12
"gryffindors"   3
"hagrid"        2
"hannah"        3
"harry's"       6
"hermione"      3
"hoggy" 1
"hogwarts"      5
"hufflepuff"    5
"hufflepuffs"   1
"i'll"  1
"i'm"   4
"i've"  2
"ickle" 1
"justin"        1
"lisa"  1
"longbottom"    1
"macdougal"     1
"malfoy"        3
"mandy" 1
"mcgonagall"    4
"millicent"     1
"mimsy" 2
"morag" 1
"mr"    1
"muggle"        2
"neville"       6
"neville's"     1
"nicholas"      3
"nott"  1
"oooooooh"      1
"parkinson"     1
"patil" 2
"percy" 17
"porpington"    1
"quidditch"     1
"quirrell"      4
"quirrell's"    3
"ravenclaw"     4
"ravenclaws"    1
"ron"   9
"ron's" 2
"scabbers"      1
"seamus"        4
"slytherin"     14
"slytherins"    1
"snape" 4
"susan" 2
"teachers'"     1
"theres"        1
"thomas"        1
"turpin"        1
"weasley"       5
"yorkshire"     1
"zabini"        1"""