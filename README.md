# Predicated Diffusion: Predicate Logic-Based Attention Guidance for Text-to-Image Diffusion Models

This code was built by modifying the official implementation of [Chefer et al., "Attend-and-Excite: Attention-Based Semantic Guidance for Text-to-Image Diffusion Models," SIGGRAPH, 2023.](https://github.com/yuval-alaluf/Attend-and-Excite) and Sueyoshi et al., "Predicated Diffusion: Predicate Logic-Based Attention Guidance for Text-to-Image Diffusion Models", CVPR, 2024.

## Usage

For Experiment (i), to generate the image of "A horse eating leaves" run

```sh
python run.py --prompt "A horse eating leaves" --attention_corr_indices [] --attention_exist_indices [2,4] --attention_leak_indices [] --attention_possession_indices [] --attention_action_indices[[3,2]] --attention_action_leak_indices [] --attention_action_weight $var1 --attention_action_leak_weight $var2
```

For Experiment (ii), to generate the image of "A man and a woman reading a book" run

```sh
python run.py --prompt "A man and a woman reading a book" --attention_corr_indices [] --attention_exist_indices [2,5,8] --attention_leak_indices [] --attention_possession_indices [] --attention_action_indices[[6,2],[6,5]] --attention_action_leak_indices [] --attention_action_weight $var1 --attention_action_leak_weight $var2
```

For Experiment (iii), to generate the image of "A woman reads a book while drinking coffee" run

```sh
python run.py --prompt "A man and a woman reading a book" --attention_corr_indices [] --attention_exist_indices [2,5,8] --attention_leak_indices [] --attention_possession_indices [] --attention_action_indices[[3,2],[7,2]] --attention_action_leak_indices [] --attention_action_weight $var1 --attention_action_leak_weight $var2
```

For Experiment (iv), to generate the image of "A man drinks coffee and a woman reads a book" run

```sh
python run.py --prompt "A man drinks coffee and a woman reads a book" --attention_corr_indices [] --attention_exist_indices [2,4,7,10] --attention_leak_indices [] --attention_possession_indices [] --attention_action_indices[[3,2],[7,8]] --attention_action_leak_indices [[3,8],[7,2]] --attention_action_weight $var1 --attention_action_leak_weight $var2
```


