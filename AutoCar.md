https://github.com/PY09052021/FE_ICE_Task1


from GoogleNews import GoogleNews
from newspaper import Article
from newspaper import Config
import pandas as pd
import nltk


user_agent = 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_11_5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/50.0.2661.102 Safari/537.36'
config = Config()
config.browser_user_agent = user_agent

googlenews=GoogleNews(start='01/01/2010',end='09/01/2021')
googlenews.search('Autonomous Cars')
result=googlenews.result()
df=pd.DataFrame(result)


for i in range(2,10):
    googlenews.getpage(i)
    result=googlenews.result()
    df=pd.DataFrame(result)
update_df = df.drop([42,112,187,200,228]) 
lst = []
for ind in update_df.index:
    d={}
    article = Article(update_df['link'][ind],config=config)
    article.download()
    article.parse()
    article.nlp()
    d['Date']=update_df['date'][ind]
    d['Media']=update_df['media'][ind]
    d['Title']=article.title
    d['Article']=article.text
    d['Summary']=article.summary
    lst.append(d)
news_df=pd.DataFrame(lst)
news_df.to_excel("articles.xlsx")

df_bbc = pd.read_csv('C:\\FE\\News_dataset.csv', sep=';')

news_df['Category'] = 'autonomous car'
df_auto = news_df[['Article','Summary','Category']]
df_auto.rename(columns = {'Article':'File_Name','Summary':'Content'},inplace = True)

df_bbc = df_bbc[df_bbc['Category'] != 'tech'].reset_index(drop = True)

frames = [df_auto,df_bbc]
df_final_news = pd.DataFrame(pd.concat(frames,ignore_index = True))

df_final_news = df_final_news.to_csv('C:\\FE\dataset.csv')

## Rest of the code is used from BBCNews example for Data Exploration and Model, so not copying here