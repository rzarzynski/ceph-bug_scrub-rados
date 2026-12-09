if(i->second.front().first < i->second.num_tokens()) 
{
  //nenver go in, if cost equal to num_tockens(),which value is max_tokens_per_subqueue
}

is it a bug?if it is, can i fix it as below:

if(i->second.front().first <= i->second.num_tokens())
