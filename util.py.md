#-*-coding:utf-8-*-
from collections import Counter
class Corpus(object):
    """Pre Work: please make sure you have filter all corpus files.
    """

    def __init__(self, corpus_file):
        self._corpus_file = corpus_file
        words = []
        with open(self._corpus_file, encoding="utf8") as f:
            for line in f.readlines():
                for word in line.strip().split(" "):
                    words.append(word)
            self.dictionary = set(words)
            self.counter = Counter(words)
            self.word2index = {word:index for index, word in enumerate(self.dictionary)}
            self.index2word = {index:word for index, word in enumerate(self.dictionary)}
    
    def seperate(self):
        """Sperate corpus """
        with open(self._corpus_file, encoding="utf8") as f:
            for line in f.readlines():
                pass

    @property
    def w2i(self):
        return self.word2index

    @property
    def i2w(self):
        return self.index2word

    def sen2i(self, sentence):
        """Get corresponding index list giving a sentence
        """
        return [self.word2index[word] for word in sentence]

    def i2sen(self, index_list):
        """Get corresponding sentence giving a index list
        """
        word_list = [self.index2word[index] for index in index_list]
        return "".join(word_list)

    def saveMeta(self):
        """Save meta data like counter, index corpus
        """
        with open("", 'a', encoding="utf8") as f:
            for word, index in self.counter.most_common(len(self.dictionary)):
                f.writelines('%s:%s\n'%(word, index))



if __name__ == "__main__":
    corpus = Corpus('corpus.txt')
    # print(corpus.w2i['你'])
    # print(corpus.i2w[1])
    # corpus.saveCouter("counter.txt")
    #
    # print(corpus.sen2i('测试，你好，你好'))
    # print(corpus.i2sen([1,2,3,4,2,3]))
