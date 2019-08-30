[![Open Source Love](https://badges.frapsoft.com/os/v1/open-source-150x25.png?v=103)](https://github.com/ellerbrock/open-source-badges/)

# 🚘 How to use CNN to do classification on tweets text?

## Contents
- TextCNN Module Architecture
- Word Embedding
- Dataset Preparation
- Training & Testing
- Performance
- Author

## TextCNN Module Architecture

The architecture of CNN used to classifying tweets text follows the work in [Convolutional neural networks for sentence classification](https://arxiv.org/abs/1408.5882).

The following code defines the architecture of CNN. 
- The parameter `vocab_len` is the length of vocabulary for word embedding and `weights` is the initial weights for word embedding.

- The first layer of the network is the Embedding layer. User can decide to use single or multiple embedding layers.
After embedding, each word, which is represented by index, will be transformed to a vector with length 300.

- Then define three parallel convolutional layers, following three ReLU layers and three MaxPool layers.

- After the final softmax layer, you can get a vector of length 2 for each tweet, indicating the probability result of the tweet to be wildfire or not wildfire related. To be detail, the probability in position of index 0 represents the probability to be real wildfire.

```python
class CNN_Text(nn.Module):

    def __init__(self, args, vocab_len, weights):
        super(CNN_Text, self).__init__()
        self.args = args

        # parameters
        V = vocab_len
        D = args.embed_dim
        C = 2
        Ci = 1  # conv layer input dimention
        Co = args.kernel_num  # conv layer output dimention
        Ks_str = args.kernel_sizes
        Ks = [int(k) for k in Ks_str.split(',')]

        # embedding layer, input_size = V, output_size = D
        self.embed = nn.Embedding(V, D)

        if args.glove_embed:
            self.embed.weight = nn.Parameter(torch.FloatTensor(weights), requires_grad=args.glove_embed_train)
        if args.multichannel:
            self.embed1 = nn.Embedding(V, D)
            self.embed1.weight = nn.Parameter(torch.FloatTensor(weights), requires_grad=False)
            Ci = 2

        # self.convs1 = nn.ModuleList([nn.Conv2d(Ci, Co, (K, D)) for K in Ks])
        self.convs1 = nn.ModuleList([nn.Conv2d(Ci, Co, (1, 300)) for K in Ks])
        self.dropout = nn.Dropout(args.dropout)
        self.fc1 = nn.Linear(len(Ks) * Co, C)

    def forward(self, input):
        x = self.embed(input)
        x = x.unsqueeze(1)

        if self.args.multichannel:
            x1 = self.embed1(input)
            x1 = x1.unsqueeze(1)
            x = torch.cat((x, x1), 1)

        x = [F.relu(conv(x)).squeeze(3) for conv in self.convs1]

        x = [F.max_pool1d(i, i.size(2)).squeeze(2) for i in x]

        x = torch.cat(x, 1)

        x = self.dropout(x)

        logit = F.softmax(self.fc1(x), dim=-1)

        return logit

```

## Word Embedding

To embed each word as a vector, I download an existed embedding file `GoogleNews-vectors-negative300.bin` from website, the vocabulary of which contains 3,000,000 different words. Through embedding, each word's dimension changes from `[1, 1]` to `[1, 300]`.

## Dataset Preparation
#### training dataset
Use this sql to select 468 tweets records from database which are labeled to be true(0).
```sql
SELECT text from records where label1 = 0 
```
Use this sql to select 532 tweets records from database which are labeled to be false(1).
```sql
SELECT text from records where label1 = 1 
```

So in all the training dataset contains 1000 different tweet records.


## Author
Yutong Wang / [@RainyTong](https://github.com/RainyTong)
