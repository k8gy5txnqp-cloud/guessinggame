# guessinggame
Projet Coursera - Bash Guessing Game



function ask_user {
    echo "Combien de fichiers se trouvent dans le répertoire actuel ?"
    read guess
}


file_count=$(ls -1 | wc -l)


while true
do
    ask_user
    if [[ $guess -eq $file_count ]]
    then
        echo "Félicitations 🎉 ! Vous avez trouvé le bon nombre de fichiers : $file_count"
        break
    elif [[ $guess -lt $file_count ]]
    then
        echo "Trop bas . Essayez encore."
    else
        echo "Trop haut . Essayez encore."
    fi
done
