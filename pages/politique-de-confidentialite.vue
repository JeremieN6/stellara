<template>
  <section class="min-h-screen py-24">
    <div class="section-shell max-w-3xl">
      <h1 class="font-display text-3xl sm:text-4xl text-white mb-10">Politique de confidentialité</h1>

      <div class="glass-panel p-8 sm:p-10 space-y-8 text-slate-300 leading-7 text-sm">
        <div>
          <h2 class="font-display text-lg text-white mb-3">Qui traite vos données</h2>
          <p>
            Stellara est édité par une personne physique (voir les
            <NuxtLink to="/mentions-legales" class="text-amber-400 hover:text-amber-300">mentions légales</NuxtLink>
            pour l'identification complète de l'éditeur). C'est cette personne qui est responsable du
            traitement de vos données personnelles au sens du Règlement Général sur la Protection des
            Données (RGPD).
          </p>
          <p class="mt-2">
            Contact pour toute question relative à vos données :
            <a href="mailto:contact.stellara@sassify.fr" class="text-amber-400 hover:text-amber-300">contact.stellara@sassify.fr</a>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Données que nous collectons</h2>
          <p class="mb-3">Selon les fonctionnalités que vous utilisez, Stellara collecte :</p>
          <ul class="list-disc pl-5 space-y-2">
            <li>
              <strong class="text-white">Pour générer votre thème natal</strong> : prénom, date de naissance,
              heure de naissance (ou une heure par défaut si vous ne la connaissez pas), lieu de naissance
              (ville, latitude et longitude), et le genre que vous indiquez dans le formulaire.
            </li>
            <li>
              <strong class="text-white">Pour vous envoyer votre rapport et nos emails</strong> : votre adresse
              email et votre prénom.
            </li>
            <li>
              <strong class="text-white">Pour la connexion par lien magique</strong> : votre adresse email et un
              jeton de connexion à usage unique, valable 20 minutes.
            </li>
            <li>
              <strong class="text-white">Pour gérer votre compte et votre abonnement</strong> : votre email, votre
              prénom, et des identifiants techniques liés à Stripe (identifiant client, identifiant
              d'abonnement, historique de facturation). Stellara ne reçoit et ne stocke jamais vos
              coordonnées bancaires : le paiement est intégralement géré par Stripe.
            </li>
            <li>
              <strong class="text-white">Si vous arrivez via un lien d'affilié</strong> : seule une information
              technique de référencement est conservée (voir "Cookies" ci-dessous) ; aucune donnée
              personnelle vous concernant n'est transmise à l'affilié.
            </li>
          </ul>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Pourquoi nous utilisons ces données</h2>
          <ul class="list-disc pl-5 space-y-2">
            <li>Calculer et générer votre thème natal et les analyses associées.</li>
            <li>Vous envoyer votre rapport et, si vous y avez consenti, des emails de suivi liés à votre thème.</li>
            <li>Créer et sécuriser votre compte, gérer votre abonnement et votre facturation.</li>
            <li>Mesurer quels canaux (blog, horoscope, affiliation) amènent des visiteurs, de façon agrégée.</li>
          </ul>
          <p class="mt-3">
            Ces traitements reposent, selon le cas, sur votre consentement (envoi d'emails de suivi),
            sur l'exécution du contrat qui nous lie (génération du rapport, abonnement) ou sur notre
            intérêt légitime à mesurer et améliorer le service.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">À qui ces données sont transmises</h2>
          <p class="mb-3">
            Stellara fait appel aux prestataires suivants, qui n'utilisent vos données que pour les besoins
            du service et ne les réutilisent pas pour leur propre compte :
          </p>
          <ul class="list-disc pl-5 space-y-2">
            <li><strong class="text-white">Stripe</strong> (États-Unis) — traitement des paiements et de la facturation.</li>
            <li><strong class="text-white">Brevo</strong> (France/UE) — envoi des emails et gestion de la relation client (reçoit votre email, prénom, signe solaire, signe lunaire et ascendant).</li>
            <li><strong class="text-white">Neon</strong> — hébergement de notre base de données.</li>
            <li><strong class="text-white">Anthropic</strong> (États-Unis) — génération par intelligence artificielle du contenu de votre rapport.</li>
            <li><strong class="text-white">OpenAI</strong> (États-Unis) — utilisé en secours pour la traduction de l'horoscope du jour.</li>
            <li><strong class="text-white">API Ninjas</strong> — fournit le contenu brut de l'horoscope du jour.</li>
            <li><strong class="text-white">OpenStreetMap / Nominatim</strong> — recherche d'adresse pour le lieu de naissance ; cette recherche est effectuée directement par votre navigateur, qui communique alors votre adresse IP à ce service.</li>
            <li><strong class="text-white">Notre hébergeur</strong> — le site est hébergé sur un serveur dédié géré par l'éditeur. <em>[Coordonnées complètes de l'hébergeur à confirmer avant publication — voir note dans les mentions légales existantes, qui mentionnent par erreur un autre hébergeur.]</em></li>
          </ul>
          <p class="mt-3">
            Certains de ces prestataires sont situés hors de l'Union européenne, notamment aux États-Unis.
            Lorsque c'est le cas, le transfert s'appuie sur les garanties prévues par ces prestataires
            (notamment des clauses contractuelles types). Nous ne vendons ni ne louons vos données à aucun tiers.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Durée de conservation</h2>
          <p>
            Nous conservons vos données le temps nécessaire aux finalités décrites ci-dessus, et au maximum
            3 ans à compter de notre dernier contact avec vous, sauf durée de conservation légale plus longue
            (notamment en matière comptable et fiscale pour les paiements). Vous pouvez demander la suppression
            de vos données à tout moment en nous contactant.
          </p>
          <p class="mt-2 text-slate-400">
            <em>À noter : à ce jour, cette suppression est traitée manuellement sur demande ; aucune purge
            automatique n'est encore en place dans nos systèmes.</em>
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Cookies et traceurs</h2>
          <p class="mb-3">Stellara utilise uniquement des cookies et stockages techniques nécessaires au fonctionnement du site :</p>
          <ul class="list-disc pl-5 space-y-2">
            <li>Un cookie de connexion, pour vous maintenir connecté à votre compte (durée : 30 jours).</li>
            <li>Un cookie de suivi d'affiliation, pour attribuer une vente à la bonne personne affiliée si vous arrivez via son lien (durée : 30 jours). Ce cookie n'est pas utilisé à des fins publicitaires.</li>
            <li>
              Des informations stockées localement dans votre navigateur (« localStorage ») : préférence
              d'affichage (thème clair/sombre), dernier signe consulté sur l'horoscope du jour, source
              d'acquisition de votre visite, et une copie locale de votre rapport en cours. Ces informations
              restent sur votre appareil et ne sont jamais transmises à un tiers publicitaire.
            </li>
          </ul>
          <p class="mt-3">
            Stellara n'utilise aucun cookie publicitaire ni aucun outil de mesure d'audience tiers
            (Google Analytics, Meta Pixel ou équivalent).
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Vos droits</h2>
          <p>
            Conformément au RGPD, vous disposez d'un droit d'accès, de rectification, d'effacement,
            de limitation et d'opposition au traitement de vos données, ainsi que d'un droit à la
            portabilité de celles-ci. Vous pouvez exercer ces droits en écrivant à
            <a href="mailto:contact.stellara@sassify.fr" class="text-amber-400 hover:text-amber-300">contact.stellara@sassify.fr</a>.
            Vous disposez également du droit d'introduire une réclamation auprès de la CNIL
            (<a href="https://www.cnil.fr" target="_blank" rel="noopener" class="text-amber-400 hover:text-amber-300">www.cnil.fr</a>)
            si vous estimez que vos droits ne sont pas respectés.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Sécurité</h2>
          <p>
            Nous mettons en œuvre les mesures techniques raisonnables pour protéger vos données
            (connexions chiffrées, accès restreint aux bases de données). Aucun système n'étant totalement
            infaillible, nous vous invitons à nous signaler toute vulnérabilité constatée à l'adresse de
            contact ci-dessus.
          </p>
        </div>

        <div>
          <h2 class="font-display text-lg text-white mb-3">Mise à jour de cette politique</h2>
          <p>
            Cette politique peut être amenée à évoluer, notamment pour refléter de nouvelles fonctionnalités
            ou de nouveaux prestataires. La date de dernière mise à jour figure ci-dessous.
          </p>
          <p class="mt-2 text-slate-500">Dernière mise à jour : décembre 2026.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
useSeoMeta({
  title: 'Politique de confidentialité — Stellara',
  robots: 'noindex',
})
</script>
