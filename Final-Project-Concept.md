# Basic Idea
I plan to make a meditation space that uses light and sound to mediate brainwave frequencies. The reading we had for today about Physical Computing's Biggest Hits (and Misses) mentions meditation helpers are a reoccurring theme in physical computing projects. The author points out that these projects typically use breathing rate or heart rate to interpret neurological activity. This article was written ten years ago so I'm not sure if affordable EEG's, like the one I will be using, had emerged in the market yet. 

# Background
### light
The use of light to mediate mental states is the theme of my honors project. Initially, I wanted to just make something interactive with LED's - like an 8-bit LED table or something. This didn't appeal to my mentor as much, and he was basically like "think about why you want to use light in the first place," which then made me think James Turrell's work at Mass Moca that I had seen last fall.

![turrell](https://static.mfah.com/app/images/865cc80f-b99b-42da-9bd6-b75fc0c38626.jpg?maxWidth=1600&maxHeight=1600&format=jpg&quality=90)
After thinking about it for a while, I realized that Turrell's works aren't "cool," they are psychoactive. I began researching the light and space movement and realized that it all came out of the 60's and 70's.

I grew up fifteen minutes away from where the original Woodstock festival took place in 1969 - Bethel, New York. To me, I saw a connection between the light and space movement and the use of psychedelics, which made Turrell's installations ever so fascinating.

This was the piece that truly blew my mind.
![ganzfeld](https://massmoca.org/wp-content/uploads/2016/12/RS94737_3-lpr-878x1319.jpg)
I think I stared at this for 10 minutes with my brother and father before we realized that it was not a projection on the wall... it was an illuminated cave. This piece is part of Turrell's "Ganzfeld" series, which is appropriately named after the Ganzfeld Effect. The Ganzfeld Effect is a phenomenon that occurs when someone is exposed to a saturated, uniform stimulus - for example, when a pilot flies into a dense fog, their field of vision is entirely disrupted by the fog. This effect usually results in hallucinations - for a pilot in a fog, they will often see things. Turrell's work does something similar by using light to remove corners in a room and filing someones entire field of vision with a uniform color and texture.

### space
I did some research on psychedelic art and architecture to find an example of how to design physical space for neurological states. I came across this truly fascinating article on the ( phenomenology of design ) [https://www-jstor-org.proxy.wexler.hunter.cuny.edu/stable/pdf/25653160.pdf?refreqid=search:bcc35bf1c681e5873be9f6f82459f182] which tells the story of Kiyoshi Izumi's design for the Yorkton Psychiatric Centre in the 1960's. Vice also covered this story in an article titled (How Kiyoshi Izumi Built the Psych Ward of the Future by Dropping Acid) 
[https://motherboard.vice.com/en_us/article/ypp8ax/how-kiyoshi-izumi-built-the-psych-ward-of-the-future-by-dropping-acid-5886b6e98308bb45d5e26ae6]. The title says it all. 

Acid was used to treat alcoholism in the 60's, and a few psychiatrists in Canada realized that the alcoholics being treated with LSD started acting like the schizophrenics. Intrigued by this observation, the psychiatrists took acid to "bridge the experience gap" between them and their patients. This led to the discovery that the actual architecture of the psychiatric center was affecting their patient's treatment, which is why Kiyoshi Izumi took acid to design the Yorkton Psychiatric Centre. The design was open, circular, and less rigid and angular as previous designs. 

### sound
The use of sound to mediate mental states was a less familiar concept to me. Part of my research included several visits to The Dream House downtown. The music was composed by La Monte Young, who manipulates the physical interference of sound waves to create a seemingly complicated 3D soundscape. Thus, no two points in the space sound the same. At first, it just sounds like noise, but after about 10-15 I felt like I was hallucinating. I was hearing things that I knew didn't exist - like muted base sounds that made me feel like I was backstage at an EDM concert or something. It was kind of surreal. 

Another artist that I researched for meditative music is Brian Eno. I grew up with Roxy Music and U2, so I was more familiar with Brian Eno the producer of Joshua Tree, not Brian Eno the father of ambient music. While his music isn't as psychoactive as La Monte Young's, I found it to be especially peaceful and calming. 

A really popular use of music for meditation actually incorporates sound wave interference into ambient music. Binaural beats and isochronic tones are two physical sound interactions used in meditation to mediate brainwave frequencies in meditation. This introduced me to the field of "brainwave entrainment," which opened up a whole new can of worms in my research.

### Brainwave Entrainment
Brainwave entrainment, or brainwave synchronization, is the "hypothesized" theory that the brain has the capacity to naturally sync with rhythmic stimuli, like pulsing beats or strobe lights. I found that audio-visual entrainment usually uses binaural beats with strobe lights to synchronize the brain. I tried to avoid strobe lights as much as possible and came across the site [mind alive](https://mindalive.com/index.cfm/store/tru-vu-omniscreen-eyesets/) which has a list of products, research papers, and resources focused on audio-visual entrainment. One of their products is [the Tru-Vu Omniscreen Multi-Color Eyeset ](https://mindalive.com/index.cfm/store/product.cf?product=3) which looks like an expensive version of Adafruit's [ Mind Machine Kit ](https://www.adafruit.com/product/287). 

### Putting it all together
After looking at Mind Alive's resources, three things stuck out to me as important tips/tricks for successful audiovisual entrainment. 1. visual stimuli must be present in the entire field of vision 2. use of binaural beats or isochronic tones and 3. avoid red light as much as possible. There are a lot of paralells to be made between brainwave entrainment and the artists I mentioned above. My job was to use this information to design a physical space for brainwave entrainment. 

For the design of the space, I wanted to make something round/circular that could contain light within the space. Binaural beats require headphones, so I didn't spend too much time thinking about sound design. Initially, I wanted to make a meditation pod, kind of like the Open Vessel design below.

![pod](https://design-milk.com/images/2018/01/Open-Vessel-meditation-pod-1.jpg)

These meditation pods usually incorporate light and some sort of sound, whether binaural beats, isochronic tones, or ambient music. But the pod design was a little boring and exclusive to me, so instead, I decided to go with a canopy design. 
![canopy](https://target.scene7.com/is/image/Target/GUEST_b55643f3-11e0-46ce-a75d-16d74ec2c149?wid=488&hei=488&fmt=webp)
Something like this, but bigger.

### Prototype
So, after that long history and background, this is what I have prototypes thus far.

![pic1](https://lh3.googleusercontent.com/CfidXzeQ1gC3xkH-VgzXnL3BlXW0RJeqFi5Jqcs_mfUhkW6sHGWdN6RRohW-Wo14z3SKl_Dn0SvZ1csiUq4vC1bHOc0HPA5fFqDB-XrYp4SMXqkhVI_iG7S9Hj8GR891CqTgtjtdZ21VnM9FLpkp867WfBhqJMXPrHVn3J5C3UzFiLYQyawqBa9fUKlYyrBsTt_N4YxVjDlnU98fqLsFlB3D0ah04P8ye9X_WzPf8rUdKdoeN_ntt8Ked1jQC7eG2wn9mKFqKYQQmHyMXltrU7NDXRcP0PoSPpxvr9tvSfRhIuajjUMttNrPlYJl9Yb-9yKSMiLbvN5LEa1yV8fGjJRpoyGuP4YTfAZrEFkDjSr0R9K9OBz9EBvv4L0-nhAIEd-STs0iVH66VTxxrWN-5-uXxoBsmXzuExe5DYHPPHMK1xsmrPmEd1QCg4yX5ROsYBIAneMbpqQm-2S4Ux1gEsH9Qxf4r0kY-_9c9m3GjhRmIs1nwuXZ_53XONg79zCs4g2jjrcN4tnGsfUg5XjXerk5ZwYF3-1rI3gl5DKykGs3Y1xKRoQ3nctp5ckjADfw4i_8RfkZ4g8lUaZ1d7fqHMlJF6QC4OcZvXFO-OAJ6QF4F67tQSjmIeE0Wmp6tFJUSUmRMJMw7opXDDhzOHLlhs32qA=w996-h1326-no)

I bought a giant lampshade from ikea and wrapped it with power mesh to create a larger "canopy."

![pic2](https://lh3.googleusercontent.com/25c7_P54TcqDSCRfEmiql4ccxEKb3Fofy5WHA5qGGkSB3oEGaWtayMVzEi55mvq2cTA6PCxqWYOmHkgrV8nIliXy3hZZ7LcL5xQTdOpt1D1OKqk7FcqGNXnVMWEjsV9XOSjB7SPJdCGCBlnPuTNep8UFLOTXxjZaqagJd2MsXe5Dxq_AN5dtWnZrPoLODeBu9QszzwFs6dX14gs6XVRAh3Yc2q7StNnCCHZfs1gwgKsVAd18nbY0vdLrIvOb1vPIqh4cxOY2zOn-Zx8gGr6rax7YCO1lXLVPkx6WDIK6W4krwjQNrZ0nYZQQfhMKEnppvd6aUv9L0e7kBMDv_3eIUXNCYmIwUwLH2oQmv_ZiGRc02phslJ_HWOzrrT_7js_enxeGZIclo2fZddEf2S_cyfLiZPQw0F26WrY5_yn7SJZzyaPKwfFJlR920J_HmVTxQObZ577-woX81XpXE8ymkn6_F7BcLGbBuyFvsaeO8ljKwYZF8KfSO6-isd5vZf--zE35npZSgu06eFZEexloRHa6BzTNFQ4TW7i3LSvDLwqivfFt-J3LFEeCCE73ZDF2zSRemTiGbMevRxETHIibmMMmfeyG7aZb_sRTC0OLH9oLLzlBp6w9GRv7W-kZePOfAT_o9ZReWkaF-UjMEUqngVJ09A=w996-h1326-no)

I need to get more fabric so I can hang it up higher. It looks kind of like shower right now, but if I get more fabric I can spread the fabric out on the floor so people can sit inside the space. 

![pic4](https://lh3.googleusercontent.com/scl9LjU-YBXkig1kKSWTInJ7iBaCmmfTEjzI7n0NF66R4cVAxb-PSF4TuuJ-eEXHLp_micLNoGqIQ1y4_Q-enhtyGnWxU6lxs6N38LT-X27ppy-qVMMs6f6sDfV4E2t7KzFjZ8w7g7XkICkif-OWc5YRuGoqj-8gWmnixErA-yYOQ3DmlmuvdXit1AD9tboeSI-2Y-_bz7bCJh1ElEGhBmH6-UW0C1uSfd5g2liRmAVBIDNTUD6iCq4lrJTUk4DwpHE0CEgFlsDuMNGDouNkrm6YOI5nnmSOIOLI98HZL8tBplHP0DRvWL_f8gKUj9ZAzuqY61zSun9lrGdc1_mShqm0WnW5cFOJrgrN3p-NVz7GswFzdXHsrCCigwb5cJY5t4RlrnOMEonwoZMbE5Uy_kQFVmsW_AzYiZUH12VdLQpoadwYPT0Tv0VRQPb6ETwgZisnLBG9fP-nEj0yM4cxGuvRc39YTdvsPz6_bjvZD3Ts6sxZKbjsEEJ8lHIQzngicIECARcypiaJjadMys8UhXjA5VJlo3yhf0tQ5-PCGAlDObbvXeMl2awUzjQ2m2scmGT-VdL9VERxa7RnZDCPJOzDxlwa7Hnu83McoYNawhJw5lBT64qctOZwqm_nXPsVMW3Y3XjsKVoYywBf2L8wq7OdTA=w996-h1326-no)

Several issues I have faced with the design of this installation deal with the power of light sources and their "throw" or the distance in which light will travel from the source. My solution so far has been to line the inside of the lampshade with irredescent vinyl because it will reflect light on the inside and block light from bleeding out of the lampshade - it was also an aesthetic decision.

I'm currently messing with ways to block light from bleeding from the top of the lamp shade. My solution so far is to use tin foil to reflect light from the top. It does an ok job, but the crinkled texture of the tin foil is actually very appealing.
 
![pic3](https://lh3.googleusercontent.com/s9NJvjfJP7_27EMyK8XMJUbn2wDo5PtStaM1rRzMAB93LjsbDmZsEocWQPvLojonWk0w93rujmBI5RJe1ZGHf8W6p7cy6KGd-SrldU8ACnIktKgrHD23rxER1CgDH0bg6uuOEdOk3PRisDryYl71c91fGj_kiAuY-wyVz45hzRhsmePIVqpcSBxoFM0ivc3T2l-WRwQM_xKq93LfvrfjwOSWBcM5jN6lQX_6KyLrk2K0eTBb5X3rN-LO8teOaXrvHTUzcA9nuAY4_qisklYapThUhLkspPGCNGkmWc-2K4wKExKsGrqwhDv5mvswfOJChfMZO22UfGJBWud8PaR2Zcj4m_KTWoVs_V4dT6kk8M0Jc1XEqFAJNt4uGfEb6ISqdbWzh5rE4UBfSpVRRmD4Y9KFmDw3p0urdf0UgGCcYo_jntvFNIigU-YA3hhUJ3qK4rNN7bNCJ4oBx8KSFZWdTomuEyVFKuhK5N6CWpfu6I9NLqgu4iQsjsvYIvUAnIBMnA2nN1TWWD3cZuZDabRMRyKeXHdUfDBKrZtfkZkUwreFApNyvKvAfGknRsP__w83cYLqh2rtnf-wmROCNUZDlreKzqdBLf7m_d_Lh9-hRUsokjYOCocAyBTbk-mImr6Bxyh3CHPG8i5eYOEoYnlW5kxcGA=w996-h1326-no)

![pic5](https://lh3.googleusercontent.com/lwFxVSEJpGgwyTz7gT-w8tGkF1FcKPn3PJ9kdBhRWAuufVkD1WEYAw62fQvtWy8K_4dch1N1trFGdtA8U7Ln0nzpS0atRFATrDnoZM7L5PuYQsdOcE1jXd3-qe2N4OKJXtlGDMQoIqDTuhPXOINlRJ5UFdQQJAHSt0GT1H_psCJj4Sgm6dL9rzoPANi6NAIohMbH2d1q33MipQg5KJEHeSac2RpEMyk2Nlhe9c4k-BQ2x1OAkf58TsE1fvp2ikax8ffrcR0uBzd2YVvkRVpKY7IiMpono5LDGaXOwcRGPsOVvH1quCpMiN17MCrS4UDzzfulmJaAgFyi77T1Nb-sDiG3Cy77vrH_xHbRMVJV5mKL55E2kMmKMm5vWYLc9jPrkQ4rH49BZNzD2V52JmWHws0k4mE730zt3I1W5QAkwPBakbp8hHDQr4sN3ZRSNROtvBdeOIN6kPEYdInYxXtpp_hOvH52msQaVRoX6bZKiD4C0AwscQL2OIjSFQAIvhfjxU8TY6DmVArVidvRfcG5TxXm1oFm4b4dL0UiLKDI3eOBqHBnO_CAOh7CMmV89GyH9v5spLD6qPwBxN87zc76V-QWyBSxZfv-ruPPkvcxHfDUZacG9Yvf68kx2lC4CxnRoFkRvGIPTzThbT3bBnEwkbsfKQ=w996-h1326-no)

I'm using 144/meter RGB neopixel strips for this piece and weaving them into wire wreath frames that I got from Michaels. These pictures show me using one strip and one wreath frame.

Over the weekend, I spray painted the wreath frames silver, and added two more light strips to the installation. I attached the neopixel strips to the wire frame with thin wire. 

Here's what that looks like now. 
![pic6](https://lh3.googleusercontent.com/uBoGF3Zs_gwa4iETV45sI4076xSM19X08VPpoYQVNMBNUJ3GgHzXLSG6f-AUBEqL-a27BZ8e0Jbj4eWtVzuGfFGmK8whPlkp_oc-P4eDuJEXDG6GClcOEfJ1CRiC-LdQXZf-gSSlkN7gqcvJOG2H1AjbILwAn5rg4OjJl5SL9ExJRoC0QS-f5yAZvMEz1I306dEyL9RCicdgFaUs1d2Qlxj63LJDzHynb5Pv8ped_ItG9sspRPWQGy6kd8rfqmBzGaeOkmiwVxvaHW8b94IzxmPZpkNjSA72ty9aNdF5xgCRP9ITTR4riNLpY08cthxCbvxG_RAtiCppOWnqni0dRCMaILo05whl8sERCMZmKhnkFQwt-zluEwhlDfOflyfJcOzvGUH-7ln8WsH8FPTRg0GCSIN4QitrdoyYb42QJ1K1qd-HII0L1d6xOgbMckp9LQ5jlgUiVk4mOvpRMDaLWqauB78CBLPh1qCY24UtvWCtFKr4eTYYowI1hmL7bX2fJgT_ElD9Hm-PXPCV2PLu6IDbJ-iVVZWXlgvM3Ty453DSAvsHTwl2Q-SOclyuyEDuu_4Kdmw1MLDPNuiUBWgT1BIP-WuI1lMU68_2V2v_ErDDVPMpje-Z0_LH_YiTRc1duMGnis4OkBvqyD5f5MGqjnYsuQ=w996-h1326-no)
![pic7](https://lh3.googleusercontent.com/9f4p7oHo58heKJTZm3PWQUagNXN-EJWnXZzm2WqXVz9f0sswN26xZhbUx-01z9OQsySdayA9xYchQe7nvtKxWhW8cL9rYpvD4zoFplHOoOwfkKJxuZeOe376gQWH16L67GIab6sesaxQJVvJFv5TNHH5YlEAR0bU9SEhFt8sypo-UUXK0JVQ3Ey0hzHlElN_keRAih0sjnODl_xn8vr8lKyLb7QnF5TdtE394_3KKlWwsEu88oumzNMRDSbvPirZdaNXyNTVMBwOmKpaXoCecpWCSxcjZJyVARqQScFqfeaMfBOo9TJOI2SsAgOKFHGmP-1IimiB5WZzdIlY5LTgPpB8qoVY3gXmHRVbvwwLrGmnFvqXq-mGM0BM-BYXjYbmBbQs70LrMyOeQOj7QtzGspGxCa9KpJ-aAfRb2mBzXPRQCq7IWv0VmpPKKS2Birb-__vjKKHlI8Frl55_yM3790KF_60kMCxI5FdpIIzBK9IYx1CqhaQzQohG1RaFRz8kqTH9HymCEGzlKoarE4CPbONt3axaTfHgNY2AuNVi3Yy7VQRv5ozpTX6bbjS7icIR52fn78aRQkEeVo2wz8lDpKYeMF8I0YNNFQWr0KmscRe2rZf5J7-MkauwbKbo5QzrMK2qG67nTIqtI3KbvrwHOsQ0qw=w996-h1326-no)

I also adhered the vinyl to the entire length of the frame.
![pic8](https://lh3.googleusercontent.com/HldF29ptsMV5t2MczjqPRlR-0Tl4TbajBfqIs9kd92y5UH-tdN2LF9lX0bDFCDtTBAKvn52mDIWU2xFg4ZiYfhblFDSmxkQw9_ZBNwMK3BNXpE33B-g0RWCaLbGgZ64mFI753YKE8lo9Y-vu-o50I6nBFKlYvWOUAsm5eEYwQ-1MuNgowdMQoNRuzVcGuYQayeTCpz8FvdUXX1BRS561JrBJRcUMkPkKAY_zQYEUCkIy-byDtphJcbMd1URUv72hYsYOxycBJD0pLIGXT9hsN2g_3JPH_sZJsJgN212DWtVWm3835NCxmcrZjs8VFxIKKvmAQkSTB1BwOPxZMp9vkJdJOAxs9jqgFFYL9MH5rBcpSjDZE7LUWcKQlcXiVhfhp6TU8RKGGII59WIHyrwLZiaXX9N-xLffyP51_q9z_BGsZZgaVzPbHT_R3Bjjz-mZQ5bL5y9RJbG0AjTF9jeiTuthxEbQ3_eoFp_P2RTxwYrnzxIOFVkfuJ8NZF_YlNSoOWqzSjZwfK7tnv7OCy25rYOF4lWeOoPQDeUuZT0DwhcqwW4kF40Noe7Ut-h1_saItueQsp7yRThJXzd6bKMa_-uu9Y-3x6SitrPoWWbxFi0F6qh9szbIHMKAetzdq3DdooU8G7VYUNSlNptzVVEm9oaPgg=w996-h1326-no)

### Physical Computing Component
For this class, I make two interfaces for the LED's - one that allows me to control the color of the LED's with a trellis keypad (buttons) and the other will allow the LED's to react to live EEG data with bluetooth and OSC messages.