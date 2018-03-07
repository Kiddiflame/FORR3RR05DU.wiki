2.1)

Naive reiknirit er yfirleitt augljósasta lausnin þegar maður er spurður um vandamál. Það gæti ekki verið klár reiknirit en mun líklega fá vinnu 

RUSSIAN er áhugaverð leið til að margfalda tölur sem nota ferli við helming og tvöföldun. Eins og venjulegur margföldun og skipting er RUSSIAN margföldun algorithm, hins vegar leyfir þú þér að margfalda tvær tvær heilar tölur með því að nota aðeins margföldun og skiptingu með 2.

russian er hraðvirkari því hann lætur tölvuna reikna mun minna með að deila það í helming hvert skipti en ekki alltaf bara mínus 1 eins og native

Verkefni 2.2

a)
`class Quick_Find:
    arr = []
    def init(self,numb):
        SharedInit(self,numb);

    def Unite(a, b, self):
        for i in range(len(self.arr)):
            if(self.arr[i]==self.arr[a]):
                self.arr[i] = self.arr[b]

class Quick_Union:
    arr = []
    def init(self,numb):
        SharedInit(self,numb);

    def Unite(a, b, self):
        self.arr[self.findRoot(self,a)] = self.findRoot(self,b)

    def findRoot(self, a):
        if(a==self.arr[a]):
            return a
        else:
            return self.findRoot(self,self.arr[a])

class Weighted_Quick_Find:
    arr = []
    def init(self,numb):
        SharedInit(self,numb);

    def Unite(a, b, self):
        A=self.findRoot(self,a)
        B=self.findRoot(self,b)
        if(A[1]>B[1]):
            self.arr[B[0]]=A[0]
        else:
            self.arr[A[0]] = B[0]

    def findRoot(self, a, depth = 0):
        if(a==self.arr[a]):
            return [a, depth]
        else:
            return self.findRoot(self,self.arr[a], (depth+1))
class Weighted_Quick_Find_With_Compression:
    arr = []
    def init(self,numb):
        SharedInit(self,numb);

    def Unite(a, b, self):
        A=self.findRoot(self,a)
        B=self.findRoot(self,b)
        if(A[1]>B[1]):
            self.arr[B[0]]=A[0]
        else:
            self.arr[A[0]] = B[0]

    def findRoot(self, a, depth = 0):
        if(a==self.arr[a]):
            return [a, depth]
        else:
            Root=self.findRoot(self,self.arr[a], (depth+1))
            self.arr[a]=Root[0]
            return Root

    def SharedInit(self,numb):
        for i in range(numb):
            self.arr[i] = i`